<script setup lang="ts">
import { computed, nextTick, provide, reactive, ref, watch } from "vue";
import DialogVue from "./global/Dialog.vue";
import WriterSettings from "./writer/WriterSettings.vue";
import WriterLevels from "./writer/WriterLevels.vue";
import FormattingBar from "./writer/FormattingBar.vue"
import CONTAINERS from "./writer/containers";
import type {ContainerNames, Container} from "./writer/containers";
import CollabEditor from "./editor/CollabEditor.vue";
import ListPickerPopup from "./global/ListPickerPopup.vue";
import ImageBrowser from "./global/ImageBrowser.vue";
import type {EditorAction, FormattingAction, Level, PostData, ReviewDraft, ReviewList, TEXT_ALIGNMENTS } from "@/interfaces";
import { DataContainerAction, LevelImage } from "@/interfaces"
import { WriterGallery} from "@/interfaces";
import { pickFont, getDominantColor, getEmbeds, addReviewLevel, modernizeReview, containerSettingsOpen, applyPalleteColor } from "@/Reviews";
import ListBackground from "./global/ListBackground.vue";
import BackgroundImagePicker from "./global/BackgroundImagePicker.vue";
import { dialog } from "@/components/ui/sizes";
import axios from "axios";
import { currentUID, modernizeList, modifyListBG, predefinedLevelList, prettyDate, updateNavbarDrafts } from "@/Editor";
import { onUnmounted } from "vue";
import router, { timeLastRouteChange } from "@/router";
import ErrorPopup from "./editor/errorPopup.vue";
import TextEditor from "./global/TextEditor.vue";
import { i18n } from "@/locales";
import { SETTINGS, hasLocalStorage, viewedPopups } from "@/siteSettings";
import NotLoggedInDialog from "./global/NotLoggedInDialog.vue";
import { onMounted } from "vue";
import { onBeforeRouteLeave, useRoute, type RouteLocationAsPathGeneric } from "vue-router";
import ReviewDrafts from "./writer/ReviewDrafts.vue";
import CarouselPicker from "./writer/CarouselPicker.vue";
import { addCEFormatting, deleteCESelection } from "./global/parseEditorFormatting";
import LevelCard from "./global/LevelCard.vue";
import { ImgFail, notifyError, summonNotification, uploadImages } from "./imageUpload";
import WriterViewer from "./writer/WriterViewer.vue";
import WriterVisuals from "./writer/WriterVisuals.vue";
import { LIST, REVIEW } from "@/writers/Writer";
import HoldButton from "./ui/HoldButton.vue";
import { shortcutListen, shortcutUnload } from "@/writers/shortcuts";
import ShortcutsPopup from "./writer/ShortcutsPopup.vue";
import containers from "./writer/containers";
import ZenModeHelp from "./writer/ZenModeHelp.vue";
import { Limit } from "@/assets/limits";
import { lastVisitedPath } from "./global/imageCache";
import PostThumbnailPreview from "./writer/PostThumbnailPreview.vue";
import UpdateMessageDialog from "./writer/UpdateMessageDialog.vue";

const props = defineProps<{
    type: number
    postID?: string
    isLoggedIn: boolean
    editing?: boolean
    editDraft?: string
}>()

const WRITER = ref([LIST, REVIEW][props.type])
const POST_DATA = ref<PostData>(WRITER.value.general.postObject())

var loadEditDraft: ReviewDraft | null = null
watch(router.currentRoute, (to, from) => {
    if (to.name != from.name) {
        WRITER.value = [LIST, REVIEW][props.type]
        drafts.value = JSON.parse(localStorage.getItem(WRITER.value.drafts.storageKey)!) ?? {}
        shortcutUnload()
        shortcutListen(WRITER.value.toolbar, doAction)
    }

    if (props.editing) {
        if (props.editDraft) {
            loadDraft(drafts.value[props.editDraft])
        }
        else if (loadEditDraft)
            loadOnlineEdit(loadEditDraft)
        else resetPost()
    }
    else
        if (props.editDraft) {
            loadDraft(drafts.value[props.editDraft])
        }
        else {
            if (loadEditDraft)
                loadDraft(loadEditDraft)
            else
                resetPost()
        }
})

document.title = `${WRITER.value.general.tabTitle} | ${i18n.global.t('other.websiteName')}`

provide("postData", POST_DATA)

const getLevelsRatings = () => {
  return [POST_DATA.value?.levels, POST_DATA.value?.ratings]
}
provide("levelsRatingsData", getLevelsRatings)


let isNowHidden = false

const embedsContent = ref()
provide("batchEmbeds", embedsContent)

const fetchEmbeds = async (fake = false) => {
    if (fake) { embedsContent.value = -1; return }

    embedsContent.value = await getEmbeds(POST_DATA.value)
}

const addToInjected = () => {
    fetchEmbeds()
}
provide("addToInjected", addToInjected)

const resetPost = () => {
    document.title = `${WRITER.value.general.tabTitle} | ${i18n.global.t('other.websiteName')}`
    POST_DATA.value = WRITER.value.general.postObject()
    containerLastAdded.value = Date.now()
    modifyListBG(POST_DATA.value.pageBGcolor, true)
    setPreviewMode(true)
    selectedContainer.value[0] = -1
    disableEdits.value = false
    reviewSave.value = { backupID: 0, lastSaved: 0 }
    loadEditDraft = null
    editDraftExists.value = null
}

const hasFollowers = ref(false)
const editDraftExists = ref<null | string>(null)
const loadingOnlineEdit = ref(false)
const loadOnlineEdit = (feedData?: ReviewDraft) => {
    editDraftExists.value = null
    loadEditDraft = null
    // Feeds draft data
    if (feedData) {
        loadDraft(feedData, true)
        return
    }
    
    loadingOnlineEdit.value = true
    axios.post(import.meta.env.VITE_API + "/pwdCheckAction.php", { id: props.postID, type: WRITER.value.general.postType }).then(res => {
        loadingOnlineEdit.value = false
        if (res.data?.data) {
            isNowHidden = res.data.hidden != 0

            if (props.type == 0)
                POST_DATA.value = modernizeList(res.data)
            else
                POST_DATA.value = modernizeReview(res.data)

            for (const key in drafts.value) {
                if (drafts.value[key].editing && drafts.value[key].editing == props.postID)
                    editDraftExists.value = key
            }

            hasFollowers.value = res.data.hasFollowers

            modifyPostName()
            fetchEmbeds()
            modifyListBG(POST_DATA.value.pageBGcolor, false)
            containerLastAdded.value = Date.now()
        }
        else {
            openDialogs.editError = true
        }
    }).catch(() => {
        loadingOnlineEdit.value = false
        openDialogs.editError = true
    })
}

const openDialogs = reactive({
    settings: false,
    levels: false,
    tags: false,
    collabs: [false, 0],
    lists: [false, 0, 0, false],
    BGpicker: [false, 0, 0],
    ratings: false,
    bgPreview: false,
    imagePicker: [false, 0, 0],
    carouselPicker: [false, 0],
    removeDialog: false,
    description: false,
    editError: false,
    userAdder: [false, 0],
    drafts: false,
    shortcuts: false,
    zenHelp: false,
    thumbPreview: false,
    updateMessage: false
})

const previewMode = ref(true)

const collabClipboard = ref([])
provide("openedDialogs", openDialogs)

const selectedContainer = ref<[number]>([-1])
provide("selectedContainer", selectedContainer)

/**
 * Array detailing the current selected column elements
 * @property {number} 0 - Topmost selected container, same as selectedContainer
 * @property {number} 1 - The column which is selected
 * @property {number} 2 - The element inside the column which is selected
 */
const selectedNestContainer = ref([-1, -1, -1])
provide("selectedNestContainer", selectedNestContainer)
selectedNestContainer.value[0]


const levelHashes = ref<number[]>([])
const updateHashes = (newVal: number[]) => levelHashes.value = newVal
provide("levelHashes", { levelHashes, updateHashes })


provide("settingsTitles", CONTAINERS)

const newID = (offset = 0) => (Date.now() + offset + JSON.stringify(POST_DATA.value).length) >> 1

const containerLastAdded = ref(0)
const containerLastTextChange = ref(0)
const setLastChange = () => containerLastTextChange.value = Date.now()
provide("lastTextChange", setLastChange)

const isMovingElement = ref<boolean>(false)
provide("isMovingElement", isMovingElement)

/** Function that creates a container object, 
 * 
 * @param key {string} Container to be added
 * @param addTo {[count, widths, align, moveContent?]} Parameter for creating (count) columns, with an array of (width) types and (align), also, can move selected content into nth column
 * @param returnOnly {boolean} The container doesn't get added into the review.
 * @param above {boolean} Container gets added above the currently selected element, instead of below.
 */
const addContainer = (key: ContainerNames, addTo?: number | number[], returnOnly = false, above = false) => {
    if (!previewMode.value) return

    // Count of all components
    let contAm = 0
    let thisContAm = 0
    if (!returnOnly) {
        POST_DATA.value.containers.forEach(c => {
            if (c.type == "twoColumns") {
                contAm += c.settings.components.forEach(n => {
                    contAm += n.length
                    // add check for limit in nested containers if you ever need to :)
                });
            }
            if (c.type == key) thisContAm += 1
            contAm += 1
        })

        if (CONTAINERS[key]?.limit && thisContAm >= CONTAINERS[key].limit) {
            errorStamp.value = Date.now()
            errorText.value = i18n.global.t('reviews.thisTypeManyCont')
            return
        }

        if (contAm >= Limit.MAX_REVIEWCONTAINERS) {
            errorStamp.value = Date.now()
            errorText.value = i18n.global.t('reviews.tooManyContainers')
            return
        }
    }

    let settingObject = {}
    for (let i = 0; i < CONTAINERS[key].settings.length; i++)
        settingObject[CONTAINERS[key].settings[i].key] = JSON.parse(JSON.stringify(CONTAINERS[key].settings[i].default))

    let containerData = {
        type: key,
        data: "",
        align: "left",
        settings: settingObject,
        extraComponents: 0,
        id: newID()
    }

    if (returnOnly) return containerData

    // Adding regular container
    if (selectedNestContainer.value[0] == -1 || !CONTAINERS[key].nestable) {
        let hasColumnizeElement = addTo?.[3] !== undefined
        if (key == "twoColumns" && addTo) {
            containerData.extraComponents = addTo[0]-2
            
            containerData.settings.components = []
            for (let i = 0; i < addTo[0]; i++) {
                containerData.settings.components.push([])
                containerData.settings.fill.push(addTo[1][i])
                containerData.settings.align.push(0)
            }

            containerData.align = addTo[2]

            // moving selected container into a column
            if (hasColumnizeElement) {
                let selElem = selectedContainer.value[0]
                containerData.settings.components[addTo[3]].splice(0,0,JSON.parse(JSON.stringify(POST_DATA.value.containers[selElem])))
                POST_DATA.value.containers.splice(selElem, 1)
                above = true
            }
        }

        if (selectedContainer.value[0] == -1 && !hasColumnizeElement) {
            POST_DATA.value.containers
                .push(containerData)
            selectedContainer.value[0] = POST_DATA.value.containers.length - 1
        } else {
            POST_DATA.value.containers
                .splice(selectedContainer.value[0] + +(!above), 0, containerData)
            selectedContainer.value[0] += 1
        }

        let ele = selectedContainer.value[0]
        if (key == 'twoColumns') {
            nextTick(() => {
                let elements = document.querySelectorAll("#reviewText > div")
                if (!elements) return
                let e = elements[ele].querySelector("article")
                if (e) {
                    setTimeout(() =>
                        e.click(), 10); // this will end in disaster one day
                }
            })
        }
    }
    // Adding into a nested container
    else {
        if (key == "twoColumns") { // Adding a column to a nest container
            POST_DATA.value.containers[selectedNestContainer.value[0]].extraComponents += 1
            POST_DATA.value.containers[selectedNestContainer.value[0]].settings.components.splice(selectedNestContainer.value[1] + addTo, 0, [])
            POST_DATA.value.containers[selectedNestContainer.value[0]].settings.fill.splice(selectedNestContainer.value[1] + addTo, 0, false)
            POST_DATA.value.containers[selectedNestContainer.value[0]].settings.align.splice(selectedNestContainer.value[1] + addTo, 0, 0)
        }
        else {
            if (selectedContainer.value[2] == -1) {
                POST_DATA.value.containers[selectedNestContainer.value[0]].settings.components[selectedNestContainer.value[1]]
                    .push(containerData)
            } else {
                POST_DATA.value.containers[selectedNestContainer.value[0]].settings.components[selectedNestContainer.value[1]]
                    .splice(selectedNestContainer.value[2] + +(!above), 0, containerData)
            }

        }
    }
    containerLastAdded.value = Date.now()
    return containerData
}

provide("addContainer", addContainer)

const removeContainer = (index: number, forceColumnRemove = false) => {
    if (!previewMode.value) return
    if (POST_DATA.value.containers[index].type == 'twoColumns' && !forceColumnRemove) {
        POST_DATA.value.containers[index].settings
        .components[selectedNestContainer.value[1]]
        .splice(selectedNestContainer.value[2], 1)
    }
    else 
        POST_DATA.value.containers.splice(index, 1)

    selectedContainer.value[0] = -1
    selectedNestContainer.value = [-1, -1, -1]
}

provide("removeContainer", removeContainer)

const setAlignment = (index: number, alignment: TEXT_ALIGNMENTS) => {
    if (!previewMode.value) return
    if (selectedContainer.value[0] == -1) return

    if (selectedNestContainer.value[0] == -1) {
        if (index < 0) return
        POST_DATA.value.containers[index].align = alignment
    }
    else {
        let nestComp = POST_DATA.value.containers[selectedNestContainer.value[0]].settings.components
        nestComp[selectedNestContainer.value[1]][selectedNestContainer.value[2]].align = alignment
    }

    containerLastAdded.value = Date.now()

}

const dataContainerCommand = (command: DataContainerAction, data: any[]) => {
    switch (command) {
        case DataContainerAction.Move:
            moveContainer(...data)
            break;
        case DataContainerAction.Remove:
            removeContainer(...data)
            break;
        case DataContainerAction.MakeParagraph:
            moveToParagraph(...data)
            break;
    }
}

const columnCommand = (index: number) => {
    let nest = POST_DATA.value.containers[selectedNestContainer.value[0]]
    let column = POST_DATA.value.containers[selectedNestContainer.value[0]].settings.components[selectedNestContainer.value[1]]
    switch (index) {
        case 0:
            addContainer("twoColumns", 0);
            break;
        case 1:
            addContainer("twoColumns", 1);
            selectedNestContainer.value[1]++;
            break;
        case 2:
        case 3:
            let duplicate = JSON.parse(JSON.stringify(nest.settings.components[selectedNestContainer.value[1]]))
            for (let i = 0; i < duplicate.length; i++) {
                if (duplicate[i] === Object(duplicate[i]))
                    duplicate[i].id = newID(i)
            }

            nest.settings.fill.splice(selectedNestContainer.value[1] + (index - 3), 0, nest.settings.fill[selectedNestContainer.value[1]])
            nest.settings.align.splice(selectedNestContainer.value[1] + (index - 3), 0, nest.settings.align[selectedNestContainer.value[1]])
            nest.settings.components
                .splice(selectedNestContainer.value[1] + (index - 3), 0, duplicate)
            nest.extraComponents += 1
            break;
        case 6: // fit width / fill space
            nest.settings.fill[selectedNestContainer.value[1]] = !nest.settings.fill[selectedNestContainer.value[1]]
            break;
        case 7:
            if (nest.settings.components.length == 2) {
                let columnData = JSON.parse(JSON.stringify(nest.settings.components[1 - selectedNestContainer.value[1]]))
                removeContainer(selectedNestContainer.value[0], true)
                POST_DATA.value.containers.splice(selectedNestContainer.value[0], 0, ...columnData.filter(x => x === Object(x)))
            }
            else {
                nest.extraComponents -= 1
                nest.settings.components.splice(selectedNestContainer.value[1], 1);
                nest.settings.fill.splice(selectedNestContainer.value[1], 1);
                nest.settings.align.splice(selectedNestContainer.value[1], 1);
            }
            break;
        case 8: moveContainer(selectedNestContainer.value[0], -1); break;
        case 9: moveContainer(selectedNestContainer.value[0], 1); break;
        case 10:
            removeContainer(selectedNestContainer.value[0], true);
            nextTick(() => selectedNestContainer.value = [-1,-1,-1])
            break;
        case 11: nest.settings.align[selectedNestContainer.value[1]] = 0; break;
        case 12: nest.settings.align[selectedNestContainer.value[1]] = 1; break;
        case 13: nest.settings.align[selectedNestContainer.value[1]] = 2; break;
        case 14: // gaps
            let settings = POST_DATA.value.containers[selectedNestContainer.value[0]].settings
            settings.gaps = !settings.gaps
    }
    // setTimeout(() => selectedNestContainer.value = nestAttay, 5); // great coding, gamingaaaas (body click event unselects containers, need to offset this)
}
provide("columnCommand", columnCommand)

const formatIndicies = [0, 1, 2, 4, 5, 6, 12]
const doFormatting = (ind: number) => {
	let el = document.activeElement
	if (!el || !el.classList.contains("dataContainer")) return
	el.dataset.modf = 1

	addCEFormatting(formatIndicies[ind], el, false)
}

const containerSettingsShown = ref([0, -1, -1])
provide("containerSettingsShown", containerSettingsShown)

const keyActivated = ref(false)
provide("keyActivated", keyActivated)

function doAction(action: FormattingAction | EditorAction, param: any, holdingShift = false) {
	switch (action) {
		case 'add':
            addContainer(param, 0, false, holdingShift);
			break;
		case 'preview':
            setFormatting()
			break;
		case 'align':
            setAlignment(selectedContainer.value[0], param)
			break;
		case 'format':
			doFormatting(param)
			break;
		case 'splitParagraph':
			splitParagraph()
            break;
		case 'columnCreate':
			let columnButton = document.querySelector("#columnCreatorButton") as HTMLButtonElement
            keyActivated.value = true
            if (columnButton)
                columnButton.click()
            break;

        case 'save':
            saveDraft(false, false);
            break;
        case 'containerDelete':
            removeContainer(selectedContainer.value[0]);
            break;
        case 'drafts':
            openDialogs.drafts = true
            break;
        case 'containerOptions':
            if (selectedNestContainer.value[1] != -1)
                containerSettingsShown.value = [3, selectedNestContainer.value[0], selectedNestContainer.value[2], selectedNestContainer.value[1]]
            else
                containerSettingsShown.value = [3, selectedContainer.value[0], -1]
            break;
        case 'shortcutsMenu':
            openDialogs.shortcuts = true
            break;
        case 'resizeSmaller':
        case 'resizeBigger':
            if (!previewMode.value) return
            let type = POST_DATA.value.containers?.[selectedContainer.value[0]]?.type
            if (type == "twoColumns") {
                type = POST_DATA.value.containers?.[selectedContainer.value[0]]?.settings.components[selectedNestContainer.value[1]][selectedNestContainer.value[2]].type
                if (containers[type]?.resizeableProperty !== undefined) {
                    let minmax = containers[type].settings[1].valueRange
                    POST_DATA.value.containers[selectedContainer.value[0]].settings.components[selectedNestContainer.value[1]][selectedNestContainer.value[2]].settings[containers[type].resizeableProperty] = Math.min(minmax[1], Math.max(minmax[0], POST_DATA.value.containers[selectedContainer.value[0]].settings.components[selectedNestContainer.value[1]][selectedNestContainer.value[2]].settings[containers[type].resizeableProperty] + (action == 'resizeBigger' ? 25 : -50)))
                }
            }
            if (containers[type]?.resizeableProperty !== undefined) {
                // SETTINGS INDEX OF THE RESIZABLE VALUE MUST BE ONE, damn you gamingas
                let minmax = containers[type].settings[1].valueRange
                let to = Math.min(minmax[1], Math.max(minmax[0], POST_DATA.value.containers[selectedContainer.value[0]].settings[containers[type].resizeableProperty] + (action == 'resizeBigger' ? 25 : -50)))
                POST_DATA.value.containers[selectedContainer.value[0]].settings[containers[type].resizeableProperty] = to
                if (type == "addCarousel")
                    POST_DATA.value.containers[selectedContainer.value[0]].settings.components.forEach(x => {
                        x.settings.height = to
                    })
            }
            break;
        case 'moveUp':
        case 'moveDown':
            moveContainer(selectedContainer.value[0], action == 'moveUp' ? -1 : 1);
            break;
        case 'addLevel':
            addReviewLevel(POST_DATA)
            break;
        case 'deselect':
            if (selectedContainer.value[0] > -1
                && document.querySelector(".modalDialog") == null    
                && document.activeElement != null
                && containerSettingsOpen.value == false
            ) {
                selectedContainer.value = [-1]
                selectedNestContainer.value = [-1, -1, -1]
                document?.activeElement?.blur()
            }
            break;
            
        case 'moveToColumn':
            if (!CONTAINERS[POST_DATA.value.containers[selectedContainer.value[0]].type].nestable) return
            isMovingElement.value = true
            keyActivated.value = true
            break;
        }
}
provide("writerAction", doAction)

const getContainerSelectedElement = () => {
    return document.querySelector("[data-selected=true]")
}

var prePreviewScrollTop = 0
const setPreviewMode = (preview: boolean) => {
    let currSelectedElement = getContainerSelectedElement()
    previewMode.value = preview

    // Resets scroll when exiting preview
    if (!previewMode.value) {
        prePreviewScrollTop = document.documentElement.scrollTop

        // Scrolls to currently selected element
        // did more harm then good
        // if (currSelectedElement != null)
        //     nextTick(() => currSelectedElement?.scrollIntoView())
    }
    else {
        if (prePreviewScrollTop != 0) {
            document.documentElement.scrollTop = prePreviewScrollTop
        }
    }
}

const previewingLevels = ref(false)
const toggleLevelPreview = () => {
    previewingLevels.value = !previewingLevels.value
}

const setFormatting = () => {
    document.activeElement?.blur()
    setPreviewMode(!previewMode.value)
}

const moveToParagraph = (currentContainerIndex: number) => {
    let isSubcontainer = POST_DATA.value.containers?.[currentContainerIndex]?.type == "twoColumns"
    if (isSubcontainer) {
        if (POST_DATA.value.containers?.[currentContainerIndex]?.settings.components[selectedNestContainer.value[1]]?.[selectedNestContainer.value[2]+1]?.type != "default")
            addContainer("default")
    }
    else {
        if (POST_DATA.value.containers?.[currentContainerIndex + 1]?.type != "default")
            addContainer("default")   
    }
}

const moveContainer = (index: number, by: number) => {
    if (!previewMode.value) return
    if (index+by < 0) return
    if (index+by >= POST_DATA.value.containers.length) return
    
    let data = POST_DATA.value.containers[index]
    POST_DATA.value.containers.splice(index, 1)
    POST_DATA.value.containers.splice(index + by, 0, data)
    selectedContainer.value[0] += by
    if (selectedNestContainer.value[0] != -1)
        selectedNestContainer.value[0] += by
}

const splitParagraph = () => {
    let selectedText = deleteCESelection(document.activeElement)
    let newPos = selectedContainer.value[0] + 1
    let newParagraph = JSON.parse(JSON.stringify(POST_DATA.value.containers[selectedContainer.value[0]]))
    newParagraph.data = selectedText[1]
    newParagraph.id = newID()
    POST_DATA.value.containers[selectedContainer.value[0]].data = selectedText[0]?.toString()
    POST_DATA.value.containers.splice(newPos, 0, newParagraph)
    containerLastAdded.value = Date.now()
}

const tagline = ref(false)

const modifyImageURL = (newUrl: string) => {
    // Review background
    if (openDialogs.imagePicker[1] == WriterGallery.ReviewBackground) {
        POST_DATA.value.titleImg[0] = newUrl
        openDialogs.bgPreview = true
        if (SETTINGS.value.colorization) {
            let img = document.createElement("img")
            img.src = POST_DATA.value.titleImg[0]
            img.onload = () => {
                POST_DATA.value.pageBGcolor = modifyListBG(getDominantColor(img).hex())
                img.remove()
            }
        }
    }
    // Level card background
    else if (openDialogs.imagePicker[1] == WriterGallery.LevelImage) {
        if (!POST_DATA.value.levels?.[openDialogs.imagePicker[2]]?.screenshots)
            POST_DATA.value.levels[openDialogs.imagePicker[2]].screenshots = []

        if (POST_DATA.value.levels[openDialogs.imagePicker[2]].screenshots.length >= Limit.LEVEL_MAXSCREENSHOTS)
            return

        if (typeof newUrl == 'string')
            newUrl = [newUrl]

        newUrl = newUrl.slice(0, Limit.LEVEL_MAXSCREENSHOTS - POST_DATA.value.levels[openDialogs.imagePicker[2]].screenshots.length)
        newUrl.forEach(img => {
            POST_DATA.value.levels[openDialogs.imagePicker[2]].screenshots.push([
                LevelImage.IMAGE,
                img,
                ""
            ])
        })
    }
    // Review thumbnail
    else if (openDialogs.imagePicker[1] == WriterGallery.ReviewThumbnail) {
        POST_DATA.value.thumbnail[0] = newUrl
    }
    // Carousel item
    else if (openDialogs.imagePicker[1] == WriterGallery.CarouselItem) {
        if (typeof newUrl == 'string')
            newUrl = [newUrl]

        let imgCurrAmount = POST_DATA.value.containers[openDialogs.carouselPicker[1]].settings.components.length
        let maxImages = Limit.CAROUSEL_MAXMEDIA - imgCurrAmount
        if (newUrl.length > maxImages)
            notifyError(ImgFail.CAROUSEL_FULL)

        let newImgs = newUrl.slice(0, maxImages)
        newImgs.forEach(x => {
            let img = addContainer("showImage", 0, true)
            img.settings.url = x
            img.settings.height = POST_DATA.value.containers[openDialogs.carouselPicker[1]].settings.height
            POST_DATA.value.containers[openDialogs.carouselPicker[1]].settings.components.push(img)
        })
    }
    // Carousel change
    else if (openDialogs.imagePicker[1] == WriterGallery.CarouselModifyItem) {
        POST_DATA.value.containers[openDialogs.carouselPicker[1]].settings.components[openDialogs.imagePicker[2]].settings.url = newUrl
    }
    // Image container
    else if (selectedNestContainer.value[0] == WriterGallery.ImageContainerNested) {
        let link = typeof newUrl == 'object' ? newUrl[0] : newUrl
        POST_DATA.value.containers[openDialogs.imagePicker[1]].settings.url = link
    }
    // Image container in nested container
    else {
        let link = typeof newUrl == 'object' ? newUrl[0] : newUrl
        let comps = POST_DATA.value.containers[selectedNestContainer.value[0]].settings.components[selectedNestContainer.value[1]]
        comps[selectedNestContainer.value[2]].settings.url = link
    }
}

const errorStamp = ref(Date.now())
const errorText = ref("")
const checkForErrors = () => {
    let check = WRITER.value.general.clientPostValidation(POST_DATA.value)
    if (!check?.success) {
        errorStamp.value = Date.now()
        errorText.value = check?.error
    }
    return check
}

const startUpload = () => {
    let check = checkForErrors()
    if (!check.success) return

    preUpload.value = [true, check.warn]
    openDialogs.settings = true
}

const reviewUploadErrors = (err: number) => {
    let errs = {
        "4": i18n.global.t('reviews.noChanges'),
        "2": i18n.global.t('reviews.loginFail'),
        "7": i18n.global.t('reviews.changesFail')
    }
    let errText = errs[err] ?? i18n.global.t('reviews.unexpectedError', [err])

    errorStamp.value = Date.now()
    errorText.value = errText
}

const uploadInProgress = ref(false)
const uploadReview = () => {
    if (uploadInProgress.value) return

    if (!checkForErrors().success) {
        openDialogs.settings = false
        return
    }

    uploadInProgress.value = true
    axios.post(import.meta.env.VITE_API + "/uploadPost.php", {
        postData: POST_DATA.value,
        postName: POST_DATA.value.reviewName,
        hidden: POST_DATA.value.private ? 1 : 0,
        postType: WRITER.value.general.postType
    }).then(res => {
        sessionStorage.setItem("uploadFinished", "1")

        if (res.data[0] != -1) router.replace(WRITER.value.general.redirectBase.replace('$', res.data[0]))
        else reviewUploadErrors(res.data[1])

        uploadInProgress.value = false
        if (!SETTINGS.value.draftNoRemove)
            removeDraft(reviewSave.value.backupID)
    })
        .catch(() => {
            errorStamp.value = Date.now()
            errorText.value = i18n.global.t('reviews.uploadFail')
            uploadInProgress.value = false
        })
}

const removeReview = () => {
    if (uploadInProgress.value) return

    uploadInProgress.value = true
    axios.post(import.meta.env.VITE_API + "/removeList.php", {
        id: props.postID,
        type: WRITER.value.general.postType
    }).then(res => {
        if (res.data == 3) router.replace("/browse/reviews")
        else {
            errorStamp.value = Date.now()
            errorText.value = i18n.global.t('reviews.removeFail')
        }
        uploadInProgress.value = false
        removeDraft(reviewSave.value.backupID)
    }).catch(() => {
        errorStamp.value = Date.now()
        errorText.value = i18n.global.t('reviews.removeFail')
        uploadInProgress.value = false
    })
}

const updateReview = (message?: string) => {
    if (uploadInProgress.value) return
    if (!checkForErrors().success) return

    if (hasFollowers.value && message === undefined) {
        openDialogs.updateMessage = true
        return
    }

    uploadInProgress.value = true
    axios.post(import.meta.env.VITE_API + "/updateList.php", {
        id: props.postID,
        type: WRITER.value.general.postType,
        listData: JSON.stringify(POST_DATA.value),
        tagline: POST_DATA.value.tagline,
        hidden: POST_DATA.value.private | 0,
        isNowHidden: isNowHidden ? "true" : "false",
        disComments: POST_DATA.value.disComments | 0,
        updateMessage: message ?? 0
    })
        .then(res => {
            sessionStorage.setItem("uploadFinished", "2")

            if (res.data[0] != -1) router.replace(WRITER.value.general.redirectBase.replace('$', res.data[0]))
            else reviewUploadErrors(res.data[1])

            uploadInProgress.value = false
            removeDraft(reviewSave.value.backupID)
        })
        .catch(() => {
            errorStamp.value = Date.now()
            errorText.value = i18n.global.t('reviews.uploadFail')
            uploadInProgress.value = false
        })
}

let autosaveInterval: number
onMounted(() => {
    if (props.editing) {
        if (props.editDraft)
            loadOnlineEdit(drafts.value[props.editDraft])
        else
            loadOnlineEdit()
    }
    else {
        if (props.editDraft)
            loadDraft(drafts.value[props.editDraft])
        else
            POST_DATA.value = WRITER.value.general.postObject()
    }

    // Add lavels from saved
    if (predefinedLevelList.value.length) {
        predefinedLevelList.value.forEach(l => addReviewLevel(POST_DATA!, l, WRITER.value.general.maxLevels))
        predefinedLevelList.value = []
    }

    if (SETTINGS.value.autosave) {
        // Save when leaving the site
        window.addEventListener("beforeunload", () => {
            if (reviewSave.value.backupID) saveDraft(false, true)
        })
        onBeforeRouteLeave((_, to) => {
            saveDraft(false, to)
        })

        autosaveInterval = setInterval(() => {
            if (!SETTINGS.value.autosave) // If setting changes, do not autosave
                return clearInterval(autosaveInterval)

            saveDraft(false, false)

        }, SETTINGS.value.autosave * 1000)
    }

    shortcutListen(WRITER.value.toolbar, doAction)
    document.documentElement.addEventListener("fullscreenchange", toggleZenMode)

    document.documentElement.addEventListener("paste", uploadPasteImage)
    window.addEventListener("drop", uploadPasteImage)
    window.addEventListener("dragover", toggleFileDrop);
})

onUnmounted(() => {
    document.documentElement.removeEventListener("fullscreenchange", toggleZenMode)
    document.documentElement.removeEventListener("paste", uploadPasteImage)
    window.removeEventListener("drop", uploadPasteImage)
    window.removeEventListener("dragover", toggleFileDrop)
    shortcutUnload()
})

var dropAllowed = true
const toggleFileDrop = (e: DragEvent) => {
    dropAllowed = e.dataTransfer?.items?.length > 0
    if (dropAllowed) {
        dropAllowed = false
        let len = e.dataTransfer?.items?.length ?? 0
        for (let i = 0; i < len; i++) {
            if (e.dataTransfer?.items[i].kind == "file") {
                e.preventDefault()
                dropAllowed = true
                break
            }
        }
    }
}

const specialUploadProgress = reactive({
    bg: false,
    thumb: false
})

enum UploadTypes {
    ADD_IMAGE,
    SET_BACKGROUND,
    SET_THUMBNAIL,
    REPL_IMAGE
}

const uploadPasteImage = (e: ClipboardEvent | DragEvent, extra?: any) => {
    if (!dropAllowed) return

    if (document.querySelector(".modalDialog"))
        return

    let active = document.activeElement
    if (active !== document.body && active?.closest("#reviewText") == null)
        return

    e.preventDefault()

    let fileCount
    if (e.type == "drop")
        fileCount = e.dataTransfer?.items.length
    else
        fileCount = e.clipboardData?.files.length

    if (fileCount) {
        let holdingShift = e?.shiftKey ?? false
        e.preventDefault()
        summonNotification(i18n.global.t('reviews.uploadingMedia')+"...", "", "loading")

        let uploadType = UploadTypes.ADD_IMAGE
        let files: FileList;
        if (e.type == "drop") {
            files = e.dataTransfer?.files

            if (e.target) {
                if ((e.target as HTMLElement).classList.contains("backgroundPicker")) {
                    specialUploadProgress.bg = true
                    uploadType = UploadTypes.SET_BACKGROUND
                }
                else if ((e.target as HTMLElement).classList.contains("thumbnailPicker")) {
                    specialUploadProgress.thumb = true
                    uploadType = UploadTypes.SET_THUMBNAIL
                }
                else if ((e.target as HTMLElement).classList.contains("imgContainer")) {
                    uploadType = UploadTypes.REPL_IMAGE
                }
            }
        }
        else
            files = e.clipboardData?.files           

        let lastFolderID = lastVisitedPath.tree[lastVisitedPath.subfolder][1]
        uploadImages(files, fileCount == 1 || uploadType != 0, lastFolderID).then(e => {
            specialUploadProgress.bg = false
            specialUploadProgress.thumb = false
            if (typeof e == "number")
                return;

            let base = import.meta.env.VITE_USERCONTENT+"/userContent/"+currentUID.value+"/"
            if (uploadType == UploadTypes.SET_BACKGROUND) {
                openDialogs.imagePicker[1] = WriterGallery.ReviewBackground
                return modifyImageURL(base+e.newImage[0]+".webp")
            }
            if (uploadType == UploadTypes.SET_THUMBNAIL) {
                openDialogs.imagePicker[1] = WriterGallery.ReviewThumbnail
                return modifyImageURL(e.newImage[0])
            }
            if (uploadType == UploadTypes.REPL_IMAGE) {
                let link = base+e.newImage[0]+".webp"
                if (typeof extra == "number")
                    POST_DATA.value.containers[extra].settings.url = link
                else
                    POST_DATA.value.containers[extra[0]].settings.components[extra[1]][extra[2]].settings.url = link
                return
            }

            if (fileCount == 1) {
                let el = addContainer("showImage", 0, false, holdingShift)
                el.settings.url = base+e.newImage[0]+".webp"
            }
            else {
                let el = addContainer("addCarousel", 0, false, holdingShift)
                e.newImage.forEach(f => {
                    let im = addContainer("showImage", 0, true)
                    im.settings.url = base+f+".webp"
                    im.settings.height = el?.settings.height
                    el.settings.components.push(im)
                })
            }
            containerLastAdded.value = Date.now()
        })
    }
}

provide("replImage", uploadPasteImage)

const preUpload = ref([false, [0, 0, 0]])

const reviewSave = ref({ backupID: 0, lastSaved: 0 })
const loadDraft = (draft: ReviewDraft, noEditCheck = false) => {
    if (!draft) {
        errorStamp.value = Date.now()
        errorText.value = i18n.global.t('reviews.draftFailLoad')
        return
    }

    // TODO: might still not work fully
    if (previewHold) {
        exitPreview()
        return nextTick(draft, noEditCheck)
    }

    editDraftExists.value = null
    loadEditDraft = null

    reviewSave.value.backupID = draft.createDate
    reviewSave.value.lastSaved = draft.saveDate

    // fixes text not being updated, when loading draft of the same post
    let data = JSON.parse(JSON.stringify(draft.reviewData))
    if (WRITER.value.general.postType == 'review') {
        POST_DATA.value.containers = []
        data = modernizeReview({data: data})
    }
    else
        // modernizeList also sets reviewName, but all list drafts should
        // have reviewName, since it was added at the same time as list drafts
        data = modernizeList({data: data})

    nextTick(() => {
        containerLastAdded.value = Date.now()
        POST_DATA.value = data
        modifyListBG(POST_DATA.value.pageBGcolor, false)
        setDraftUrl(reviewSave.value.backupID.toString())
        modifyPostName()
        fetchEmbeds()
    })
}

let previewHold: [ReviewList, object] | null
const disableEdits = ref(false)
var outsideDrafts = false
var previewID: string | null = null

const containerHelpDisabled = computed(() => disableEdits.value)
provide("containerHelpDisabled", containerHelpDisabled)
const previewDraft = (previewData: ReviewList, previewIDSaved: string, previewingOutsideDrafts = false) => {
    if (!previewData) {
        errorStamp.value = Date.now()
        errorText.value = i18n.global.t('reviews.draftFailLoad')
        return
    }

    if (WRITER.value.general.postType == 'list')
        previewData = modernizeList({data: previewData})
    else
        previewData = modernizeReview({data: previewData})

    previewHold = [POST_DATA.value, embedsContent.value]
    POST_DATA.value = JSON.parse(JSON.stringify(previewData))
    previewID = previewIDSaved
    modifyPostName()
    fetchEmbeds(true)
    modifyListBG(previewData.pageBGcolor, false)
    setPreviewMode(false)
    disableEdits.value = true
    openDialogs.drafts = false
    if (previewingOutsideDrafts)
        outsideDrafts = true
}
const exitPreview = () => {
    if (disableEdits.value == 2) {
        document.body.style.overflow = "clip"
        disableEdits.value = false
        previewingLevels.value = false
        let i = 0
        prevLevelColors.map(x => {
            POST_DATA.value.levels[i++].color = x
        })
        return
    }

    if (!previewHold) return

    previewID = null
    POST_DATA.value = previewHold[0]
    embedsContent.value = previewHold[1]
    modifyListBG(previewHold[0].pageBGcolor, false)
    previewHold = null

    modifyPostName()
    setPreviewMode(true)
    disableEdits.value = false
    if (!outsideDrafts)
        openDialogs.drafts = true

    outsideDrafts = false
}

const previewApply = () => {
    disableEdits.value = false
    setPreviewMode(true)
    previewHold = null
    setDraftUrl(previewID)
    previewID = null
}

const setDraftUrl = (draftID: string) => {
    let url = new URL(location.href)
    if (url.searchParams.get("draft") != draftID) {
        let editID = drafts.value[draftID].editing
        if (editID)
            router.push(`/edit/${WRITER.value.general.postType}/${editID}?draft=${draftID}`)
        else
            router.push(`/make/${WRITER.value.general.postType}?draft=${draftID}`)
    }
}

const drafts = ref<{[draftKey: string]: ReviewDraft}>(JSON.parse(localStorage.getItem(WRITER.value.drafts.storageKey)!) ?? {})
const saveDraft = (saveAs: boolean, leavingPage: RouteLocationAsPathGeneric | boolean = false) => {
    if (!WRITER.value.drafts.draftabilityConstraint(POST_DATA.value)) return
    if (disableEdits.value) return
    let now = Date.now()
    let backupID: number;
    let preview = WRITER.value.drafts.parsePreview(POST_DATA.value)

    let editing = 0;
    if (props.editing)
        editing = parseInt(props.postID!)

    if (reviewSave.value.backupID == 0 || saveAs) {
        let saveAsName = POST_DATA.value.reviewName || i18n.global.t('editor.unnamedReview')
        if (saveAs && reviewSave.value.backupID != 0) {
            saveAsName = saveAsName + ' ' + i18n.global.t("reviews.copy1")
        }

        drafts.value[now] = {
            reviewData: POST_DATA.value,
            name: saveAsName,
            createDate: now,
            saveDate: now,
            wordCount: preview.counter,
            previewTitle: preview.title,
            previewParagraph: preview.preview
        }
        if (editing && !saveAs)
            drafts.value[now].editing = editing

        backupID = now
        // setDraftUrl(backupID.toString())
    }
    else {
        // do not save without any recent changes
        // maybe will add
        // missing stuff like changing settings
        // if (containerLastAdded.value < now-SETTINGS.value.autosave*1000 || containerLastTextChange.value < now-SETTINGS.value.autosave*1000)
        //     return

        backupID = reviewSave.value.backupID
        let newDrafts: {[stamp: string]: ReviewDraft} = {}

        for (const [key, el] of Object.entries(drafts.value)) {
            if (key == backupID) continue

            newDrafts[key] = el
        }

        // move current saved draft to top
        newDrafts[backupID] = drafts.value[backupID]

        newDrafts[backupID].reviewData = POST_DATA.value
        newDrafts[backupID].saveDate = now
        newDrafts[backupID].wordCount = preview.counter
        newDrafts[backupID].previewTitle = preview.title
        newDrafts[backupID].previewParagraph = preview.preview

        // rename unnamed draft
        if (newDrafts[backupID].name == i18n.global.t('editor.unnamedReview'))
            newDrafts[backupID].name = POST_DATA.value.reviewName

        if (editing)
            newDrafts[backupID].editing = editing

        drafts.value = newDrafts
    }

    reviewSave.value = { backupID: backupID, lastSaved: now }

    updateNavbarDrafts(props.type == 1, drafts.value)
    // TODO: if saving drafts in multiple browser tabs, changes will override each other
    // since we're only fetching drafts on page load
    localStorage.setItem(WRITER.value.drafts.storageKey, JSON.stringify(drafts.value))
}

const removeDraft = (key: number) => {
    if (!drafts.value[key]) return

    if (key == reviewSave.value.backupID) reviewSave.value = { backupID: 0, lastSaved: 0 }
    delete drafts.value[key]
    updateNavbarDrafts(props.type == 1, drafts.value)
    localStorage.setItem(WRITER.value.drafts.storageKey, JSON.stringify(drafts.value))
}

const burstTimer = ref(Date.now()) // makes "last saved" in footer less jarring
setInterval(() => burstTimer.value = Date.now(), Limit.SAVETIMER_TIMEOUT)
const pretty = computed(() => prettyDate(Math.max(1, (burstTimer.value - reviewSave.value.lastSaved) / 1000)))

const listPickerPick = (level: Level | Level[]) => {
    if (level?.length)
        level.forEach(l => addReviewLevel(POST_DATA!, l, WRITER.value.general.maxLevels))
    else
        addReviewLevel(POST_DATA!, level, WRITER.value.general.maxLevels)
}

const goFullscreen = () => {
    if (document.fullscreenElement)
        document.exitFullscreen()
    else if (SETTINGS.value.fsZenMode)
        document.documentElement.requestFullscreen({navigationUI: "hide"})
    else
        toggleZenMode()
}

const zenMode = ref(false)
const toggleZenMode = () => {
    if (WRITER.value.general.postType != 'review') return
    zenMode.value = !zenMode.value
    openDialogs.bgPreview = false
    let navbar = document.querySelector("#navbar") as HTMLDivElement
    let footer = document.querySelector("#footer") as HTMLDivElement
    if (zenMode.value) {
        navbar.style.display = "none"
        footer.style.display = "none"

        openDialogs.zenHelp = true
        document.documentElement.style.setProperty("--siteBackground", "#060606");
        document.documentElement.style.setProperty("--primaryColor", "#1c1c1c");
        document.documentElement.style.setProperty("--secondaryColor", "#1c1c1c");
        document.documentElement.style.setProperty("--brightGreen", "#b7b7b7");
        (document.getElementById("siteTheme") as HTMLMetaElement).setAttribute("theme-color", "#1c1c1c");
    }
    else {
        modifyListBG(POST_DATA.value?.pageBGcolor)
        if (document.fullscreenElement != null)
            document.exitFullscreen()
        
        navbar.style.display = null
        footer.style.display = null
    }
}

const addPreset = (ind: number) => {
    if (POST_DATA.value.containers.length > 0) return

    switch (ind) {
        case 0:
            addContainer("heading1")
            addContainer("default")
            break;
        case 1:
            addContainer("showLevel")
            addContainer("default")
            nextTick(() => {
                POST_DATA.value.containers[0].settings.pickedIndex = 0
                POST_DATA.value.containers[0].align = "center"
            })
            break;
        case 2:
            addContainer("showRating")
            addContainer("default")
            nextTick(() => {
                POST_DATA.value.containers[0].settings.show = 3
                POST_DATA.value.containers[0].align = "center"
            })
            break;
    }
}

const collabEditor = ref<HTMLDialogElement>()
const shortcutsPopup = ref<HTMLDialogElement>()
const editingShortcut = ref(false)

const doShortcutEdit = () => {
    shortcutUnload()
    editingShortcut.value = true
}
const endShortcutEdit = () => {
    shortcutListen(WRITER.value.toolbar, doAction)
    editingShortcut.value = false
}

const modifyPostName = () => {
    let titleTag = document.querySelector("title")!
    if (POST_DATA.value.reviewName.length)
        titleTag.innerText = `${i18n.global.t('editor.editor')}: ${POST_DATA.value.reviewName} | ${i18n.global.t("other.websiteName")}`
    else
        titleTag.innerText = `${WRITER.value.general.tabTitle} | ${i18n.global.t("other.websiteName")}`
}

var prevLevelColors: any = []
const previewPallete = () => {
    prevLevelColors = POST_DATA.value.levels.map(x => x.color)
    document.body.style.overflow = "auto"
    previewingLevels.value = true
    disableEdits.value = 2
    applyPalleteColor(POST_DATA.value)
}
provide("previewPallete", previewPallete)

const taglineInput = ref<HTMLInputElement>()

</script>

<template>
    <section v-if="loadingOnlineEdit"
        class="flex flex-col gap-8 items-center mt-10 text-center text-white opacity-40">
        <img class="w-32 animate-spin" src="@/images/loading.webp" alt="">
        <span class="text-2xl">{{ $t('other.loading') }}...</span>
    </section>

    <section v-if="openDialogs.editError"
        class="flex flex-col gap-3 items-center mt-10 text-center text-white opacity-40">
        <img class="w-64" src="@/images/listError.svg" alt="">
        <span class="text-2xl">{{ $t('reviews.editError') }}</span>
    </section>

    <div v-else-if="!isLoggedIn && hasLocalStorage()">
        <NotLoggedInDialog :mess="$t('editor.loginToCreateReviews')" />
    </div>

    <div v-else-if="!hasLocalStorage()" class="flex flex-col gap-4 justify-center items-center mx-auto mt-5">
        <img src="../images/disCookies.svg" class="w-48 opacity-20" alt="">
        <h1 class="max-w-sm text-2xl text-center text-white opacity-20">{{ $t('editor.cookDisabled') }}</h1>
    </div>

    <main v-else-if="POST_DATA" v-show="!loadingOnlineEdit" class="px-2">
        <ErrorPopup :error-text="errorText" :previewing="false" :stamp="errorStamp" />

        <ListBackground v-if="openDialogs.bgPreview" :image-data="POST_DATA.titleImg"
            :list-color="POST_DATA.pageBGcolor" />

        <DialogVue :open="openDialogs.settings" @close-popup="openDialogs.settings = false; preUpload[0] = false"
            :title="$t('other.settings')" :width="dialog.medium">
            <WriterSettings :uploading="preUpload" :writer="WRITER" @upload="uploadReview" />
            <DialogVue :open="openDialogs.description" @close-popup="openDialogs.description = false"
                :title="$t('editor.descriptionEditor')" :width="dialog.xl">
                <TextEditor :edit-value="POST_DATA" />
            </DialogVue>
        </DialogVue>

        <DialogVue :title="$t('help.Lists')" :open="openDialogs.lists[0]" @close-popup="openDialogs.lists[0] = false"
            :width="dialog.large">
            <ListPickerPopup @close-popup="openDialogs.lists[0] = false" :data="POST_DATA.containers"
                :only-pick-levels="openDialogs.lists[2]" :only-pick-lists="openDialogs.lists[3]" @add-level="listPickerPick" />
        </DialogVue>

        <DialogVue :open="openDialogs.BGpicker[0]" @close-popup="openDialogs.BGpicker[0] = false" disable-tap-close
            :title="$t('other.imageSettings')" :width="dialog.xl">
            <BackgroundImagePicker
                :disable-controls="openDialogs.BGpicker[1] == 1"
                :force-aspect-height="[0, 100, 150][openDialogs.BGpicker[1]]"
                :source="[POST_DATA.titleImg, POST_DATA.levels?.[openDialogs?.BGpicker?.[2]]?.BGimage?.image, POST_DATA.thumbnail][openDialogs.BGpicker[1]]" />
        </DialogVue>

        <DialogVue :open="openDialogs.carouselPicker[0]" @close-popup="openDialogs.carouselPicker[0] = false"
            :title="$t('reviews.carMedia')">
            <CarouselPicker :post-data="POST_DATA" />
        </DialogVue>

        <DialogVue :open="openDialogs.imagePicker[0]" @close-popup="openDialogs.imagePicker[0] = false"
            :title="$t('reviews.bgImage')" :width="dialog.large">
            <ImageBrowser
                :disable-external="[WriterGallery.ReviewThumbnail, WriterGallery.LevelImage].includes(openDialogs.imagePicker[1])"
                :allow-multiple-picks="[WriterGallery.CarouselItem, WriterGallery.LevelImage].includes(openDialogs.imagePicker[1])"
                :unselectable="false"
                @close-popup="openDialogs.imagePicker[0] = false"
                @pick-image="modifyImageURL"
            />
        </DialogVue>

        <DialogVue :open="openDialogs.drafts" @close-popup="openDialogs.drafts = false" :title="$t('reviews.drafts')"
            :width="dialog.medium">
            <template #icon><img src="@/images/searchOpaque.svg" alt="" class="-mr-1 w-4"></template>
            <ReviewDrafts @save="saveDraft" :drafts="drafts" :in-use-i-d="reviewSave.backupID" ref="draftPopup" :writer="WRITER"
                @load="setDraftUrl($event.createDate.toString())"
                @revert="loadDraft"
                @preview="previewDraft"
                @remove="removeDraft"
                @close="openDialogs.drafts = false" />
        </DialogVue>

        <DialogVue :open="openDialogs.shortcuts" @close-popup="!editingShortcut && (openDialogs.shortcuts = false)" :title="$t('reviews.keysh')"
            :width="dialog.medium" :side-button-text="$t('other.profiles')" :action="shortcutsPopup?.profilePopupOpen">
            <template #icon><img src="@/images/key.svg" id="shortcutPopupButton" alt="" class="-mr-1 w-5"></template>
            <ShortcutsPopup ref="shortcutsPopup" @editing="doShortcutEdit" @finished-edit="endShortcutEdit" />
        </DialogVue>

        <DialogVue :open="openDialogs.collabs[0]" @close-popup="openDialogs.collabs[0] = false" :title="$t('collabTools.funny1')" :width="dialog.xl" :side-button-text="$t('navbar.saved')" :action="collabEditor?.openSaved">
            <template #icon>
                <img src="@/images/savedMobHeader.svg" alt="" class="-mr-1 w-4">
            </template>
            <CollabEditor
                @close-popup="openDialogs.collabs[0] = false"
                ref="collabEditor"
                :level-array="POST_DATA.levels"
                :index="openDialogs.collabs[1]"
                :clipboard="collabClipboard"
            />
        </DialogVue>

        <DialogVue :open="openDialogs.zenHelp && !viewedPopups.zenModeHelp" :width="dialog.medium" header-disabled>
            <ZenModeHelp @close="openDialogs.zenHelp = false" />
        </DialogVue>

        <DialogVue :open="openDialogs.thumbPreview" @close-popup="openDialogs.thumbPreview = false" :title="$t('editor.browsePreview')" :width="dialog.medium">
            <PostThumbnailPreview :data="POST_DATA" :is-list="type == 0" />
        </DialogVue>

        <DialogVue :open="openDialogs.updateMessage" @close-popup="openDialogs.updateMessage = false" :title="$t('reviews.updMess')" :width="dialog.medium">
            <UpdateMessageDialog @update="openDialogs.updateMessage = false; updateReview($event)" :is-review="type == 1" :lang="POST_DATA.language" />
        </DialogVue>

        <section class="max-w-[90rem] flex flex-col gap-y-16 mx-auto">
            <!-- Hero -->
            <div v-show="!zenMode" class="flex flex-col items-center mt-8 text-center"
                :class="{ 'pointer-events-none opacity-20': disableEdits }">
                <input v-model="POST_DATA.reviewName" @input="modifyPostName" type="text" :maxlength="40" :disabled="editing || disableEdits"
                    :placeholder="WRITER.general.titlePlaceholder"
                    class="text-6xl max-sm:text-5xl text-center disabled:opacity-70 disabled:cursor-not-allowed max-w-[85vw] font-black text-white bg-transparent border-b-2 border-b-transparent focus-within:border-b-lof-400 outline-none">
                <button v-if="!(POST_DATA?.tagline ?? '').length && !tagline" :disabled="disableEdits" @click="tagline = true; $nextTick(() =>taglineInput?.focus())"
                    class="flex gap-2 justify-center items-center mt-3 font-bold text-white">
                    <img src="@/images/plus.svg" class="w-6" alt="">
                    <span>{{ $t('reviews.addTagline') }}</span>
                </button>
                <div v-else class="flex gap-2 items-center w-2/5 text-white group">
                    <input type="text" ref="taglineInput" v-once :maxlength="60" v-model="POST_DATA.tagline" :disabled="disableEdits"
                        class="mt-2 text-lg italic text-center bg-transparent border-b-2 outline-none grow border-b-transparent focus-within:border-lof-400"
                        :placeholder="WRITER.general.placeholderTaglines[Math.floor(Math.random() * WRITER.general.placeholderTaglines.length)]">
                    <button @click="POST_DATA.tagline = ''; tagline = false" :disabled="disableEdits">
                        <img src="@/images/trash.svg" alt=""
                            class="hidden p-1 w-6 bg-black bg-opacity-40 rounded-md min-w-6 group-focus-within:block button">
                    </button>
                </div>
            </div>

            <!-- Back from draft preview -->
            <div v-if="disableEdits"
                class="flex fixed top-14 left-1/2 z-40 flex-col p-1 w-96 text-white rounded-md -translate-x-1/2 bg-greenGradient">
                <span v-if="disableEdits == 2" class="mb-2 text-xl text-center">{{ $t('editor.palPreview') }}</span>
                <span v-else class="mb-2 text-xl text-center">{{ $t('reviews.preview') }}</span>
                <div class="flex gap-1">
                    <button @click="exitPreview" class="flex gap-2 p-1 bg-black bg-opacity-40 rounded-md grow"><img src="@/images/close.svg"
                            class="w-5" alt="">{{ $t('other.close') }}</button>
                    <button v-if="disableEdits != 2" @click="previewApply" class="flex gap-2 p-1 bg-black bg-opacity-40 rounded-md grow"><img src="@/images/checkThick.svg"
                            class="w-5" alt="">{{ $t('other.use') }}</button>
                </div>
            </div>

            <!-- Warn about already existing edit draft -->
            <section v-if="editDraftExists && !disableEdits && drafts[editDraftExists]" class="rounded-md gap-3 flex p-3 max-w-[30rem] w-full mx-auto text-white border border-lof-400 bg-lof-100">
                <img src="@/images/edit.svg" class="w-8" alt="">
                <div class="w-full">
                    <span class="text-xl font-bold">{{ $t('reviews.draftExists') }}...</span>
                    <p class="text-white text-opacity-40">{{ $t('reviews.lastEdited') }}: {{ prettyDate((Date.now() - drafts[editDraftExists].saveDate) / 1000) }}</p>
                    <div class="flex gap-2 mt-2 max-sm:flex-col">
                        <button @click="setDraftUrl(editDraftExists)" class="flex gap-2 p-2 bg-black bg-opacity-40 rounded-md button grow"><img src="@/images/checkThick.svg" class="w-5" alt="">{{ $t('other.use') }}</button>
                        <button @click="previewDraft(drafts[editDraftExists].reviewData, editDraftExists, true)" class="flex gap-2 p-2 button"><img src="@/images/view.svg" class="w-5" alt="">{{ $t('other.preview') }}</button>
                        <button @click="editDraftExists = null" class="flex gap-2 p-2 button"><img src="@/images/close.svg" class="w-4" alt="">{{ $t('other.cancel') }}</button>
                    </div>
                </div>
            </section>

            <!-- Levels -->
            <WriterLevels
                v-if="!zenMode"
                @toggle-preview="toggleLevelPreview()"
                @preview-draft="previewDraft(drafts[$event].reviewData, $event, true)"
                @load-draft="setDraftUrl"
                @save-draft="saveDraft(false, false)"
                :subtext="WRITER.general.levelsSubtext"
                :max-levels="WRITER.general.maxLevels"
                :drafts="WRITER.general.postType == 'list' ? drafts : null"
                :last-saved="[reviewSave.backupID, pretty]"
                :disabled="disableEdits"
                :post-type="WRITER.general.postType"
            />

            <!-- Level Preview -->
            <section v-if="previewingLevels" class="flex flex-col gap-2 items-center">
                <LevelCard v-for="(l, index) in POST_DATA.levels" v-bind="l" :disable-stars="true"
                    :level-index="index" :uploader-uid="currentUID" />
            </section>

            <!-- Editor -->
            <WriterViewer
                v-if="WRITER.general.allowWriter"
                @call-command="dataContainerCommand($event.command, $event.data)"
                :zen-mode="zenMode"
                :writer-data="POST_DATA"
                :editable="previewMode"
                :container-last-added="containerLastAdded"
            >
                <template #header>
                    <!-- Formatting -->
                    <FormattingBar v-show="!zenMode" :class="{ 'pointer-events-none opacity-20': disableEdits }"
                        :selected-nest="selectedNestContainer" @set-formatting="setFormatting"
                        :bar-disabled="!previewMode"
                        @add-container="(el, above) => addContainer(el, 0, false, above)"
                        @set-alignment="setAlignment(selectedContainer[0], $event)"
                        @split-paragraph="splitParagraph" :writer="WRITER" />
                    
                    <!-- Help when no components in writer -->
                    <component
                        :is="WRITER.general.writerHelp"
                        v-if="!POST_DATA.containers.length"
                        
                        @preview-draft="previewDraft(drafts?.[$event]?.reviewData, $event, true)"
                        @load-draft="setDraftUrl"
                        @preset="addPreset"

                        :inverted="POST_DATA.whitePage"
                        :writer="WRITER"
                        :post="POST_DATA"
                        :show-drafts="reviewSave.backupID == 0"
                        :drafts="drafts"
                    />
                </template>
                <template #footer>
                    <section v-if="!disableEdits && POST_DATA.containers.length" :class="{'invert': POST_DATA.whitePage}" class="grid font-[poppins] grid-cols-2 mt-4 text-lg sm:grid-cols-3">
                        <button @click="saveDraft(false)" class="py-1 text-base text-white rounded-md opacity-20 transition-opacity hover:opacity-80 hover:bg-white hover:bg-opacity-10">
                            <img src="@/images/symbolicSave.svg" class="inline mr-3 w-6" alt="">
                            <span v-if="reviewSave.backupID == 0">{{ $t('other.save') }}</span>
                            <span v-else>{{ pretty }}</span>
                        </button>
                        <button @click="openDialogs.shortcuts = true" class="py-1 text-white rounded-md opacity-20 transition-opacity max-sm:hidden hover:opacity-80 hover:bg-white hover:bg-opacity-10">
                            <img src="@/images/key.svg" class="inline mr-3 w-6" alt="">
                            <span>{{ $t('reviews.keysh') }}</span>
                        </button>
                        <button @click="goFullscreen()" class="py-1 text-white rounded-md opacity-20 transition-opacity hover:opacity-80 hover:bg-white hover:bg-opacity-10">
                            <img src="@/images/zen.svg" class="inline mr-3 w-6" alt="">
                            <span>{{ $t('reviews.zenMode') }}</span>
                        </button>
                    </section>
                </template>
            </WriterViewer>
                
            <!-- Decoration -->
            <WriterVisuals
                v-show="!zenMode"
                :disabled="disableEdits"
                :writer-enabled="WRITER.general.allowWriter"
                :postData="POST_DATA"
                :uploading="specialUploadProgress"
            />

            <!-- Footer buttons (upload, settings...) -->
            <div v-show="!zenMode" class="flex gap-3 justify-center items-center mt-2 text-xl">

                <button @click="openDialogs.settings = true" :disabled="disableEdits" class="flex gap-2 px-2 py-1 rounded-md text-lof-400 hover:underline">
                    <span>{{ $t('other.settings') }}</span>
                </button>

                <button :disabled="uploadInProgress || disableEdits" v-if="!editing" @click="startUpload()" class="flex gap-4 px-3 py-2 font-bold text-black rounded-md button bg-lof-400">
                    <img v-if="uploadInProgress" src="@/images/loading.webp" class="my-auto w-4 h-4 animate-spin" alt="">
                    <img v-else src="@/images/upload.svg" alt="" class="w-7">
                    <span>{{ $t('editor.upload') }}</span>
                </button>
                <div class="flex gap-2" v-else>
                    <button :disabled="uploadInProgress || disableEdits" @click="updateReview()" class="flex gap-4 px-3 py-2 font-bold text-black rounded-md button bg-lof-400">
                        <img v-if="uploadInProgress" src="@/images/loading.webp" class="my-auto w-4 h-4 animate-spin" alt="">
                        <img v-else src="@/images/upload.svg" alt="" class="w-7">
                        <span class="max-sm:hidden">{{ $t('editor.update') }}</span>
                    </button>
                    <HoldButton @pushed="removeReview()" :hold-time="0.8" :disabled="uploadInProgress">
                        <img src="@/images/del2.svg" alt="" class="relative z-10 w-7">
                    </HoldButton>
                </div>

                <button @click="openDialogs.drafts = true" :disabled="disableEdits" class="flex gap-2 px-2 py-1 rounded-md text-lof-400 hover:underline">
                    <span >{{ $t('reviews.drafts') }}</span>
                </button>

            </div>
        </section>

    </main>
</template>

<style></style>
