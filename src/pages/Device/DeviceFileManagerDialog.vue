<script setup lang="ts">
import {computed, nextTick, onMounted, onUnmounted, ref} from 'vue'
import {testActionSet, testActionUnset} from '../../utils/test'
import FileExt from '../../components/common/FileExt.vue'
import {t} from '../../lang'
import {Dialog} from '../../lib/dialog'
import {mapError} from '../../lib/error'
import {DeviceRecord, EnumDeviceStatus} from '../../types/Device'
import {useDeviceStore} from '../../store/modules/device'

type FileRecord = {
    checked: boolean
    name: string
    size: number
    sizeBytes?: number
    isDirectory: boolean
    updateTime: string
}

const visible = ref(false)
const isEditPath = ref(false)
const device = ref({} as DeviceRecord)
const filePath = ref('')
const filePathEditing = ref('')
const fileRecords = ref<FileRecord[]>([])
const isListView = ref(true) // 默认显示列表视图
const inputRef = ref<HTMLInputElement | null>(null) // 输入框引用

// 排序状态：field=name|updateTime|size, order=asc|desc
type SortState = {field: string; order: 'asc' | 'desc'}
const currentSort = ref<SortState>({field: 'name', order: 'asc'})

const SORT_OPTIONS: {field: string; order: 'asc' | 'desc'; labelKey: string}[] = [
    {field: 'name', order: 'asc', labelKey: 'common.sortByName'},
    {field: 'name', order: 'desc', labelKey: 'common.sortByName'},
    {field: 'updateTime', order: 'asc', labelKey: 'common.sortByTime'},
    {field: 'updateTime', order: 'desc', labelKey: 'common.sortByTime'},
    {field: 'size', order: 'asc', labelKey: 'common.sortBySize'},
    {field: 'size', order: 'desc', labelKey: 'common.sortBySize'},
]

const getSortFieldLabelKey = (field: string) => {
    if (field === 'updateTime') return 'common.sortByTime'
    if (field === 'size') return 'common.sortBySize'
    return 'common.sortByName'
}

const setSort = (field: string, order: 'asc' | 'desc') => {
    currentSort.value = {field, order}
}

const show = (d: DeviceRecord) => {
    if (d.status !== EnumDeviceStatus.CONNECTED) {
        Dialog.tipError(t('device.notConnected'))
        return
    }
    if (d.raw?.seedConnected) {
        Dialog.tipError(t('device.seedDeviceUnsupported'))
        return
    }
    visible.value = true
    device.value = d
    filePath.value = '/sdcard'
    doRefresh().then()
}

const filePathSeg = computed(() => {
    return filePath.value.split('/').filter((s) => s)
})

const isRootPath = computed(() => filePathSeg.value.length === 0)

const checkedFileRecords = computed(() => {
    return fileRecords.value.filter((f) => f.checked)
})

const checkedFileOnlyRecords = computed(() => {
    return fileRecords.value.filter((f) => f.checked && !f.isDirectory)
})

const sortedFileRecords = computed(() => {
    const {field, order} = currentSort.value
    return [...fileRecords.value].sort((a, b) => {
        if (field === 'updateTime') {
            const timeA = new Date(a.updateTime).getTime()
            const timeB = new Date(b.updateTime).getTime()
            return order === 'asc' ? timeA - timeB : timeB - timeA
        } else if (field === 'size') {
            return order === 'asc' ? a.size - b.size : b.size - a.size
        } else {
            return order === 'asc' ? a.name.localeCompare(b.name) : b.name.localeCompare(a.name)
        }
    })
})

const doRefresh = async () => {
    Dialog.loadingOn()
    try {
        const files = await window.$mapi.adb.fileList(device.value.id, filePath.value || '/')
        fileRecords.value = files.map((f) => {
            return {
                checked: false,
                name: f.name,
                size: f.size,
                sizeBytes: f.sizeBytes,
                isDirectory: f.type === 'directory',
                updateTime: f.updateTime,
            }
        })
    } catch (e: any) {
        fileRecords.value = []
        Dialog.tipError(mapError(e?.message || e || t('device.fileListError')))
    } finally {
        Dialog.loadingOff()
    }
}

const doOpen = (f: FileRecord) => {
    if (f.isDirectory) {
        filePath.value = (filePath.value.endsWith('/') ? filePath.value : filePath.value + '/') + f.name
        doRefresh().then()
    }
}

const doUp = () => {
    const segs = filePathSeg.value
    if (segs.length > 0) {
        segs.pop()
        filePath.value = '/' + segs.join('/')
        doRefresh().then()
    }
}

const doEditPath = async () => {
    isEditPath.value = true
    filePathEditing.value = filePath.value
    // 下一次tick后，输入框自动获取焦点
    await nextTick()
    inputRef.value?.focus()
}

const doEditPathConfirm = () => {
    filePath.value = filePathEditing.value
    isEditPath.value = false
    doRefresh().then()
}

// 传输进度：上传 / 下载期间在弹窗内展示，不使用全局遮罩（否则挡住进度条）
const transferRunning = ref(false)
const transferTitle = ref('')
const transferDetail = ref('')
const transferPercent = ref(0)

type UploadNode = {
    name: string
    localPath: string
    isDirectory: boolean
    size: number
    children?: UploadNode[]
}

type UploadOp =
    | {type: 'mkdir'; remotePath: string}
    | {type: 'delete'; remotePath: string}
    | {type: 'push'; localPath: string; remotePath: string; size: number}

type UploadConflict = {
    relativePath: string
    localType: 'file' | 'directory'
    remoteType: 'file' | 'directory'
}

type ConflictStrategy = 'keepBoth' | 'skip' | 'overwrite'

const conflictVisible = ref(false)
const conflictItems = ref<UploadConflict[]>([])
const conflictStrategy = ref<ConflictStrategy>('keepBoth')
const conflictPreview = computed(() => conflictItems.value.slice(0, 8))
let conflictResolve: ((strategy: ConflictStrategy | null) => void) | null = null

const joinPath = (base: string, name: string) => {
    return `${(base || '').replace(/\/+$/, '')}/${name}`
}

const baseName = (path: string) => {
    const parts = path.split(/[\\/]/)
    return parts[parts.length - 1] || ''
}

const resetTransfer = () => {
    transferRunning.value = false
    transferTitle.value = ''
    transferDetail.value = ''
    transferPercent.value = 0
}

const onTransferProgress = (stats: {bytesTransferred?: number; percent?: number | null}) => {
    if (typeof stats?.percent === 'number') transferPercent.value = stats.percent
}

const doDelete = async () => {
    const files = checkedFileRecords.value
    if (files.length === 0) {
        Dialog.tipError(t('device.fileSelectFirst'))
        return
    }
    try {
        await Dialog.confirm(t('device.fileDeleteConfirm'))
    } catch {
        return
    }
    Dialog.loadingOn(t('device.fileDeleting'))
    const failed: string[] = []
    let deleted = 0
    try {
        for (let f of files) {
            try {
                await window.$mapi.adb.fileDelete(device.value.id, joinPath(filePath.value, f.name))
                deleted++
            } catch (e: any) {
                failed.push(`${f.name}：${mapError(e?.message || e || '')}`)
            }
        }
    } finally {
        Dialog.loadingOff()
    }
    if (failed.length === 0) {
        Dialog.tipSuccess(t('device.fileDeleteSuccess'))
    } else if (deleted === 0) {
        Dialog.tipError(`${t('common.failed')}：${failed.join('、')}`)
    } else {
        Dialog.tipError(
            t('device.fileDeletePartial', {
                success: `${deleted}`,
                failed: `${failed.length}`,
            }) + `：${failed.join('、')}`,
        )
    }
    doRefresh().then()
}

const readLocalNode = async (localPath: string, name: string): Promise<UploadNode> => {
    const stat = await window.$mapi.file.stat(localPath, {isDataPath: false})
    if (!stat.isDirectory) {
        return {name, localPath, isDirectory: false, size: stat.size}
    }
    const children = await window.$mapi.file.list(localPath, {isDataPath: false})
    const nodes: UploadNode[] = []
    for (const child of children) {
        nodes.push(await readLocalNode(child.pathname, child.name))
    }
    return {name, localPath, isDirectory: true, size: 0, children: nodes}
}

const shellQuote = (value: string) => `'${value.replace(/'/g, `'\\''`)}'`

const uniqueRemoteName = (entries: Map<string, 'file' | 'directory'>, name: string, isDirectory: boolean) => {
    if (!entries.has(name)) return name
    let base = name
    let ext = ''
    if (!isDirectory) {
        const idx = name.lastIndexOf('.')
        if (idx > 0) {
            base = name.slice(0, idx)
            ext = name.slice(idx)
        }
    }
    let i = 1
    while (entries.has(`${base} (${i})${ext}`)) i++
    return `${base} (${i})${ext}`
}

const createRemotePlanner = () => {
    const entriesCache = new Map<string, Map<string, 'file' | 'directory'>>()
    const virtualDirs = new Map<string, Map<string, 'file' | 'directory'>>()
    const ensureEntries = async (remoteDir: string) => {
        const key = remoteDir || '/'
        if (entriesCache.has(key)) return entriesCache.get(key)!
        let entries: Map<string, 'file' | 'directory'>
        if (virtualDirs.has(key)) {
            entries = virtualDirs.get(key)!
        } else {
            entries = new Map()
            try {
                const files = await window.$mapi.adb.fileList(device.value.id, key)
                for (const f of files) {
                    entries.set(f.name, f.type === 'directory' ? 'directory' : 'file')
                }
            } catch {
                // Directory may not exist yet or cannot be listed; treat as empty
            }
        }
        entriesCache.set(key, entries)
        return entries
    }
    const markVirtual = (remoteDir: string) => {
        const key = remoteDir || '/'
        const entries = new Map<string, 'file' | 'directory'>()
        virtualDirs.set(key, entries)
        entriesCache.set(key, entries)
    }
    return {ensureEntries, markVirtual}
}

const detectUploadConflicts = async (nodes: UploadNode[], targetDir: string) => {
    const planner = createRemotePlanner()
    const conflicts: UploadConflict[] = []
    const walk = async (node: UploadNode, parentRemote: string, relPrefix: string) => {
        const entries = await planner.ensureEntries(parentRemote)
        const existing = entries.get(node.name)
        const rel = relPrefix ? `${relPrefix}/${node.name}` : node.name
        if (node.isDirectory) {
            if (existing === 'file') {
                conflicts.push({relativePath: rel, localType: 'directory', remoteType: 'file'})
            } else if (existing === 'directory') {
                for (const child of node.children || []) {
                    await walk(child, joinPath(parentRemote, node.name), rel)
                }
            }
            return
        }
        if (existing) {
            conflicts.push({relativePath: rel, localType: 'file', remoteType: existing})
        }
    }
    for (const node of nodes) {
        await walk(node, targetDir, '')
    }
    return conflicts
}

const buildUploadOps = async (nodes: UploadNode[], targetDir: string, strategy: ConflictStrategy) => {
    const {ensureEntries, markVirtual} = createRemotePlanner()
    const ops: UploadOp[] = []
    const walk = async (node: UploadNode, parentRemote: string) => {
        const entries = await ensureEntries(parentRemote)
        const existing = entries.get(node.name)
        let name = node.name
        let remotePath = joinPath(parentRemote, name)
        if (existing === undefined) {
            entries.set(name, node.isDirectory ? 'directory' : 'file')
        } else if (node.isDirectory && existing === 'directory') {
            // Merge into the existing folder; nested duplicates are resolved one by one
            for (const child of node.children || []) {
                await walk(child, remotePath)
            }
            return
        } else if (strategy === 'skip') {
            return
        } else if (strategy === 'keepBoth') {
            name = uniqueRemoteName(entries, node.name, node.isDirectory)
            remotePath = joinPath(parentRemote, name)
            entries.set(name, node.isDirectory ? 'directory' : 'file')
        } else {
            const localType = node.isDirectory ? 'directory' : 'file'
            if (existing !== localType) {
                ops.push({type: 'delete', remotePath})
            }
            entries.set(name, localType)
        }
        if (node.isDirectory) {
            markVirtual(remotePath)
            ops.push({type: 'mkdir', remotePath})
            for (const child of node.children || []) {
                await walk(child, remotePath)
            }
        } else {
            ops.push({type: 'push', localPath: node.localPath, remotePath, size: node.size})
        }
    }
    for (const node of nodes) {
        await walk(node, targetDir)
    }
    return ops
}

const askConflictStrategy = (conflicts: UploadConflict[]): Promise<ConflictStrategy | null> => {
    conflictItems.value = conflicts
    conflictStrategy.value = 'keepBoth'
    conflictVisible.value = true
    return new Promise((resolve) => {
        conflictResolve = resolve
    })
}

const doConflictConfirm = () => {
    conflictVisible.value = false
    conflictResolve?.(conflictStrategy.value)
    conflictResolve = null
}

const doConflictCancel = () => {
    conflictVisible.value = false
    conflictResolve?.(null)
    conflictResolve = null
}

const uploadPaths = async (paths: string[]) => {
    if (!paths.length) return
    const nodes: UploadNode[] = []
    try {
        for (const p of paths) {
            const name = baseName(p)
            if (name) nodes.push(await readLocalNode(p, name))
        }
    } catch (e: any) {
        Dialog.tipError(mapError(e?.message || e || ''))
        return
    }
    if (!nodes.length) return
    const targetDir = filePath.value || '/'
    transferRunning.value = true
    transferTitle.value = t('device.fileUploading')
    transferDetail.value = ''
    transferPercent.value = 0
    let succeeded = 0
    try {
        const conflicts = await detectUploadConflicts(nodes, targetDir)
        let strategy: ConflictStrategy = 'keepBoth'
        if (conflicts.length > 0) {
            const picked = await askConflictStrategy(conflicts)
            if (!picked) {
                resetTransfer()
                return
            }
            strategy = picked
        }
        const ops = await buildUploadOps(nodes, targetDir, strategy)
        if (ops.length === 0) {
            resetTransfer()
            Dialog.tipSuccess(t('device.fileUploadNothing'))
            return
        }
        const totalBytes = ops.reduce((sum, op) => sum + (op.type === 'push' ? op.size : 0), 0)
        let completedBytes = 0
        const failedMessages: string[] = []
        for (let i = 0; i < ops.length; i++) {
            const op = ops[i]
            const label = baseName(op.remotePath) || op.remotePath
            transferDetail.value = `(${i + 1}/${ops.length}) ${label}`
            transferPercent.value = totalBytes > 0 ? Math.round((completedBytes / totalBytes) * 100) : 0
            try {
                if (op.type === 'mkdir') {
                    await window.$mapi.adb.shell(device.value.id, `mkdir -p ${shellQuote(op.remotePath)}`)
                    succeeded++
                } else if (op.type === 'delete') {
                    await window.$mapi.adb.fileDelete(device.value.id, op.remotePath)
                } else {
                    await window.$mapi.adb.filePush(device.value.id, op.localPath, op.remotePath, {
                        progress: (stats: {bytesTransferred?: number}) => {
                            if (totalBytes <= 0) return
                            const current = Math.min(stats?.bytesTransferred || 0, op.size || 0)
                            transferPercent.value = Math.max(
                                0,
                                Math.min(100, Math.round(((completedBytes + current) / totalBytes) * 100)),
                            )
                        },
                    })
                    completedBytes += op.size || 0
                    succeeded++
                }
            } catch (e: any) {
                failedMessages.push(`${label}：${mapError(e?.message || e || '')}`)
            }
        }
        if (failedMessages.length === 0) {
            Dialog.tipSuccess(t('device.fileUploadSuccess'))
        } else if (succeeded === 0) {
            Dialog.tipError(`${t('common.failed')}：${failedMessages.slice(0, 5).join('、')}`)
        } else {
            Dialog.tipError(
                t('device.fileUploadPartial', {
                    success: `${succeeded}`,
                    failed: `${failedMessages.length}`,
                }) + `：${failedMessages.slice(0, 5).join('、')}`,
            )
        }
    } catch (e: any) {
        Dialog.tipError(mapError(e?.message || e || ''))
    } finally {
        resetTransfer()
        if (succeeded > 0) doRefresh().then()
    }
}

const uploadPath = async (path: string) => {
    await uploadPaths([path])
}

const doUpload = async () => {
    const res: any = await window.$mapi.file.openFile({
        properties: ['multiSelections'],
    })
    if (!res) return
    const paths = Array.isArray(res) ? res : [res]
    await uploadPaths(paths)
}

const doUploadFolder = async () => {
    const path = await window.$mapi.file.openDirectory()
    if (!path) return
    await uploadPaths([path])
}

const pullFile = async (deviceId: string, sourcePath: string, targetPath: string) => {
    await window.$mapi.adb.filePull(deviceId, sourcePath, targetPath, {
        progress: onTransferProgress,
    })
}

const doDownload = async () => {
    const path = await window.$mapi.file.openDirectory()
    if (!path) return
    const files = checkedFileRecords.value
    if (files.length === 0) {
        Dialog.tipError(t('device.fileSelectFirst'))
        return
    }
    transferRunning.value = true
    transferTitle.value = t('status.downloading')
    transferPercent.value = 0
    const failed: string[] = []
    let downloaded = 0
    try {
        for (let i = 0; i < files.length; i++) {
            const f = files[i]
            const sourcePath = joinPath(filePath.value, f.name)
            const targetPath = path + '/' + f.name
            transferDetail.value = `(${i + 1}/${files.length}) ${f.name}`
            transferPercent.value = 0
            try {
                if (f.isDirectory) {
                    await downloadDirectory(device.value.id, sourcePath, targetPath)
                } else {
                    await pullFile(device.value.id, sourcePath, targetPath)
                }
                downloaded++
            } catch (e: any) {
                failed.push(`${f.name}：${mapError(e?.message || e || '')}`)
            }
        }
    } finally {
        resetTransfer()
    }
    if (failed.length === 0) {
        Dialog.tipSuccess(t('device.downloadSuccess'))
    } else if (downloaded === 0) {
        Dialog.tipError(`${t('common.failed')}：${failed.join('、')}`)
    } else {
        Dialog.tipError(
            t('device.fileDownloadPartial', {
                success: `${downloaded}`,
                failed: `${failed.length}`,
            }) + `：${failed.join('、')}`,
        )
    }
}

const downloadDirectory = async (deviceId: string, sourcePath: string, targetPath: string) => {
    // 创建目标文件夹
    await window.$mapi.file.mkdir(targetPath, {isDataPath: false})
    // 获取源文件夹内容
    const files = await window.$mapi.adb.fileList(deviceId, sourcePath)
    for (let f of files) {
        const newSourcePath = sourcePath + '/' + f.name
        const newTargetPath = targetPath + '/' + f.name
        if (f.type === 'directory') {
            await downloadDirectory(deviceId, newSourcePath, newTargetPath)
        } else {
            await pullFile(deviceId, newSourcePath, newTargetPath)
        }
    }
}

const toggleView = () => {
    isListView.value = !isListView.value
}

const toggleSortByName = () => {
    const {field, order} = currentSort.value
    if (field === 'name') {
        currentSort.value = {field: 'name', order: order === 'asc' ? 'desc' : 'asc'}
    } else {
        currentSort.value = {field: 'name', order: 'asc'}
    }
}

const toggleSortByModifiedTime = () => {
    const {field, order} = currentSort.value
    if (field === 'updateTime') {
        currentSort.value = {field: 'updateTime', order: order === 'asc' ? 'desc' : 'asc'}
    } else {
        currentSort.value = {field: 'updateTime', order: 'desc'}
    }
}

function testSeed() {
    visible.value = true
    isEditPath.value = false
    device.value = {
        id: 'test-device',
        name: t('device.testDevice'),
        type: 'usb',
        status: EnumDeviceStatus.CONNECTED,
    } as DeviceRecord
    filePath.value = '/sdcard'
    filePathEditing.value = ''
    fileRecords.value = [
        {
            checked: false,
            name: 'Download',
            size: 0,
            sizeBytes: 0,
            isDirectory: true,
            updateTime: '2024-01-01 10:00:00',
        },
        {
            checked: false,
            name: 'demo.txt',
            size: 12,
            sizeBytes: 12,
            isDirectory: false,
            updateTime: '2024-01-02 10:00:00',
        },
    ]
}

function selectFirst() {
    if (fileRecords.value[0]) fileRecords.value[0].checked = true
}

function testEditPath(path: string) {
    isEditPath.value = true
    filePathEditing.value = path
    filePath.value = path
    isEditPath.value = false
}

const deviceStore = useDeviceStore()

onMounted(() => {
    testActionSet('device.fileManager.show', () => {
        const record = deviceStore.records[0]
        if (record) show(record)
    })
    testActionSet('device.fileManager.seed', () => testSeed())
    testActionSet('device.fileManager.toggleView', () => toggleView())
    testActionSet('device.fileManager.sortByName', () => toggleSortByName())
    testActionSet('device.fileManager.sortByModifiedTime', () => toggleSortByModifiedTime())
    testActionSet('device.fileManager.sortBySizeAsc', () => setSort('size', 'asc'))
    testActionSet('device.fileManager.sortBySizeDesc', () => setSort('size', 'desc'))
    testActionSet('device.fileManager.sortByTimeAsc', () => setSort('updateTime', 'asc'))
    testActionSet('device.fileManager.editPath', (path: string) => testEditPath(path))
    testActionSet('device.fileManager.up', () => testEditPath(''))
    testActionSet('device.fileManager.selectFirst', () => selectFirst())
    testActionSet('device.fileManager.uploadPath', (path: string) => uploadPath(path))
})

onUnmounted(() => {
    testActionUnset('device.fileManager.show')
    testActionUnset('device.fileManager.seed')
    testActionUnset('device.fileManager.toggleView')
    testActionUnset('device.fileManager.sortByName')
    testActionUnset('device.fileManager.sortByModifiedTime')
    testActionUnset('device.fileManager.sortBySizeAsc')
    testActionUnset('device.fileManager.sortBySizeDesc')
    testActionUnset('device.fileManager.sortByTimeAsc')
    testActionUnset('device.fileManager.editPath')
    testActionUnset('device.fileManager.up')
    testActionUnset('device.fileManager.selectFirst')
    testActionUnset('device.fileManager.uploadPath')
})

defineExpose({
    show,
    testSeed,
    doOpen,
    doUp,
    doEditPath,
    doEditPathConfirm,
    doDelete,
    doUpload,
    doDownload,
    uploadPath,
    toggleView,
    toggleSortByName,
    toggleSortByModifiedTime,
    setSort,
    selectFirst,
    testEditPath,
})
</script>

<template>
    <a-modal v-model:visible="visible" width="min(1000px, 95vw)" :footer="false" title-align="start">
        <template #title>
            {{ $t('device.fileManager') }}
        </template>
        <div style="height: 60vh; margin: -0.5rem" class="">
            <div class="flex flex-col h-full">
                <div class="flex-shrink-0 flex items-center">
                    <div
                        v-if="!isEditPath"
                        class="border px-2 w-full h-10 border-solid border-gray-200 rounded flex items-center"
                    >
                        <a-button type="text" style="color: #999">
                            <template #icon>
                                <i-lucide-house />
                            </template>
                        </a-button>
                        <a-breadcrumb :max-count="4" class="flex-grow min-h-10" @click="doEditPath">
                            <a-breadcrumb-item v-if="isRootPath">/</a-breadcrumb-item>
                            <a-breadcrumb-item v-for="s in filePathSeg" :key="s">
                                {{ s }}
                            </a-breadcrumb-item>
                        </a-breadcrumb>
                    </div>
                    <div v-else class="h-10 w-full flex items-center">
                        <!-- 点击确认按钮、失去焦点都触发确认 -->
                        <a-input
                            ref="inputRef"
                            v-model="filePathEditing"
                            @pressEnter="doEditPathConfirm"
                            @blur="doEditPathConfirm"
                        >
                            <template #prepend>
                                <div class="cursor-pointer" @click="isEditPath = false">
                                    <i-lucide-x />
                                </div>
                            </template>
                            <template #append>
                                <div class="cursor-pointer" @click="doEditPathConfirm">
                                    <i-lucide-check />
                                </div>
                            </template>
                        </a-input>
                    </div>
                </div>
                <div v-if="transferRunning" class="pb-2">
                    <a-progress :percent="transferPercent" size="small" :show-text="true" />
                    <div class="text-xs text-gray-500 mt-1">{{ transferTitle }} {{ transferDetail }}</div>
                </div>
                <div class="py-2 flex items-center">
                    <a-button class="mr-1" @click="doUp" :disabled="filePathSeg.length === 0 || transferRunning">
                        <template #icon>
                            <i-lucide-chevron-left />
                        </template>
                    </a-button>
                    <a-button class="mr-1" @click="doUpload" :disabled="transferRunning">
                        <template #icon>
                            <i-lucide-upload />
                        </template>
                        {{ $t('common.addFile') }}
                    </a-button>
                    <a-button class="mr-1" @click="doUploadFolder" :disabled="transferRunning">
                        <template #icon>
                            <i-lucide-folder-open />
                        </template>
                        {{ $t('device.fileUploadFolder') }}
                    </a-button>
                    <a-button class="mr-1" @click="doDownload" :disabled="transferRunning">
                        <template #icon>
                            <i-lucide-download />
                        </template>
                        {{ $t('common.download') }}
                    </a-button>
                    <a-button
                        class="mr-1"
                        @click="doDelete"
                        :disabled="checkedFileRecords.length === 0 || transferRunning"
                    >
                        <template #icon>
                            <i-lucide-trash-2 />
                        </template>
                        {{ $t('common.delete') }}
                    </a-button>
                    <a-button class="mr-1" @click="toggleView">
                        <template #icon>
                            <i-lucide-list v-if="isListView" />
                            <i-lucide-layout-grid v-else />
                        </template>
                        {{ isListView ? $t('common.viewGrid') : $t('common.viewList') }}
                    </a-button>
                    <a-dropdown trigger="click">
                        <a-button class="mr-1">
                            <template #icon>
                                <i-lucide-chevron-up v-if="currentSort.order === 'asc'" />
                                <i-lucide-chevron-down v-else />
                            </template>
                            {{ $t(getSortFieldLabelKey(currentSort.field)) }}
                        </a-button>
                        <template #content>
                            <a-doption
                                v-for="opt in SORT_OPTIONS"
                                :key="opt.field + '-' + opt.order"
                                @click="setSort(opt.field, opt.order)"
                            >
                                <template #icon>
                                    <i-lucide-check
                                        v-if="currentSort.field === opt.field && currentSort.order === opt.order"
                                    />
                                </template>
                                {{ $t(opt.labelKey) }}
                                <span v-if="opt.order === 'asc'">↑</span>
                                <span v-else>↓</span>
                            </a-doption>
                        </template>
                    </a-dropdown>
                </div>
                <div class="flex-grow overflow-auto border border-solid border-gray-200 rounded p-2">
                    <div v-if="isListView" class="flex flex-col">
                        <div
                            v-for="f in sortedFileRecords"
                            class="flex items-center border-b border-gray-200 p-2"
                            :key="f.name"
                        >
                            <div class="flex items-center flex-grow" @click="doOpen(f)" style="cursor: pointer">
                                <FileExt :is-folder="f.isDirectory" :name="f.name" size="30px" class="mr-2" />
                                <div class="flex-grow">
                                    <span class="font-medium">{{ f.name }}</span>
                                    <span class="text-gray-500 text-sm ml-2">({{ f.size }} bytes)</span>
                                    <span class="text-gray-400 text-sm ml-2">| {{ f.updateTime }}</span>
                                </div>
                            </div>
                            <div>
                                <a-checkbox v-model="f.checked" class="mr-2" />
                            </div>
                        </div>
                    </div>
                    <div v-else class="flex flex-wrap">
                        <div v-for="f in sortedFileRecords" class="w-1/6 p-2" :key="f.name">
                            <div class="border border-solid border-gray-200 rounded-lg mb-2 p-2 relative">
                                <div class="text-center p-3 cursor-pointer" @click="doOpen(f)">
                                    <FileExt :is-folder="f.isDirectory" :name="f.name" size="60%" />
                                </div>
                                <div class="text-center text-sm" style="overflow: scroll">
                                    {{ f.name }}
                                </div>
                                <div class="absolute right-2 top-2">
                                    <a-checkbox v-model="f.checked" class="mr-2" />
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </a-modal>
    <a-modal
        v-model:visible="conflictVisible"
        width="min(520px, 92vw)"
        :footer="false"
        :mask-closable="false"
        title-align="start"
        @cancel="doConflictCancel"
    >
        <template #title>
            {{ $t('device.fileConflictTitle') }}
        </template>
        <div class="text-sm mb-2">{{ $t('device.fileConflictDesc', {count: `${conflictItems.length}`}) }}</div>
        <div class="max-h-40 overflow-auto border border-solid border-gray-200 rounded p-2 mb-3 text-xs">
            <div v-for="c in conflictPreview" :key="c.relativePath" class="py-0.5 break-all">
                {{ c.relativePath }}
            </div>
            <div v-if="conflictItems.length > conflictPreview.length" class="text-gray-400">
                … {{ conflictItems.length - conflictPreview.length }}
            </div>
        </div>
        <a-radio-group v-model="conflictStrategy" class="flex flex-col gap-2">
            <a-radio value="keepBoth">{{ $t('device.fileConflictKeepBoth') }}</a-radio>
            <a-radio value="skip">{{ $t('device.fileConflictSkip') }}</a-radio>
            <a-radio value="overwrite">{{ $t('device.fileConflictOverwrite') }}</a-radio>
        </a-radio-group>
        <div class="flex justify-end mt-4">
            <a-button class="mr-2" @click="doConflictCancel">{{ $t('common.cancel') }}</a-button>
            <a-button type="primary" @click="doConflictConfirm">{{ $t('common.confirm') }}</a-button>
        </div>
    </a-modal>
</template>
