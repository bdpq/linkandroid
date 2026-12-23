<script setup lang="ts">
import {nextTick, ref} from 'vue'
import {t} from '../../lang'
import {mapError} from '../../lib/error'
import {useDeviceStore} from '../../store/modules/device'
import {EnumDeviceStatus} from '../../types/Device'
import LogPanel from '../../components/common/LogPanel.vue'
import {runTaskPythonCode, taskMissingDependencies} from './TaskRuntime'
import TaskHistoryDialog from './TaskHistoryDialog.vue'

const emit = defineEmits<{
    done: []
}>()

const visible = ref(false)
const isRunning = ref(false)
const logPanel = ref<InstanceType<typeof LogPanel> | null>(null)
const taskName = ref('')
const historyDialog = ref<InstanceType<typeof TaskHistoryDialog> | null>(null)
const historyTaskUuid = ref('')
const missingDeps = ref<string[]>([])
const installingDeps = ref(false)
let runController: {stop: () => void; send: (data: any) => void} | null = null
let currentTask: {
    id: number
    uuid?: string
    name: string
    code: string
    language: string
    requirement?: string
    description?: string
    device_ids?: string
    run_on_all_devices?: number
    auto_repair?: number
} | null = null
let currentRunId: number | string | null = null

const doStopRun = () => {
    if (runController) {
        runController.stop()
        runController = null
    }
}

const queuedWaitRunId = ref<number | string | null>(null)

/** 排队未开始时取消，主进程会把等待中的那条记录标成已取消 */
const doCancelQueued = async () => {
    if (!queuedWaitRunId.value) return
    await window.$mapi.task.cancelQueuedRun(queuedWaitRunId.value)
}

/** 优先使用任务保存的「运行设置」设备; 未配置则自动取所有已连接设备 */
const resolveTaskDeviceIds = (task: {device_ids?: string; run_on_all_devices?: number}): string[] => {
    const connectedDeviceIds = useDeviceStore()
        .records.filter((d) => d.status === EnumDeviceStatus.CONNECTED)
        .map((d) => d.id)
    if (task.run_on_all_devices === 1) {
        return connectedDeviceIds
    }
    const bound = (task.device_ids || '')
        .split(',')
        .map((id) => id.trim())
        .filter((id) => id.length > 0)
    return bound.length > 0 ? bound : connectedDeviceIds
}

const runTaskInternal = async (task: {
    id: number
    uuid?: string
    name: string
    code: string
    language: string
    requirement?: string
    description?: string
    device_ids?: string
    run_on_all_devices?: number
    auto_repair?: number
}) => {
    currentTask = task
    taskName.value = task.name
    isRunning.value = true
    visible.value = true
    missingDeps.value = []
    await nextTick()
    logPanel.value?.clear()

    const deviceIds = resolveTaskDeviceIds(task)

    if (deviceIds.length === 0) {
        logPanel.value?.printSystem(t('hint.selectDeviceFirst'))
        isRunning.value = false
        return
    }

    const deviceId = deviceIds[0]

    // 同一任务只跑一轮：忙时排队，上一轮结束后自动开始
    const gateToken = `manual-${task.id}-${Date.now()}-${Math.random().toString(36).slice(2, 8)}`
    const gate = await window.$mapi.task.acquireRun(task.id, deviceIds, gateToken)
    let queuedRunId: number | string | null = null
    if (gate.status === 'queued' && gate.runId) {
        queuedRunId = gate.runId
        queuedWaitRunId.value = gate.runId
        logPanel.value?.printSystem(t('task.queuedWaiting'))
        const waited = await window.$mapi.task.waitRunGranted(gate.runId)
        queuedWaitRunId.value = null
        if (waited.status !== 'granted') {
            logPanel.value?.printSystem(t('task.queuedCancelled'))
            isRunning.value = false
            return
        }
    }
    const releaseGate = () => {
        void window.$mapi.task.releaseRun(task.id, gateToken)
    }

    // Create run record
    const now = new Date().toISOString()
    let runId: number | string | null = null
    try {
        if (queuedRunId) {
            runId = queuedRunId
            await window.$mapi.db.update(
                `UPDATE task_run SET updated_at = ?, status = ?, started_at = ? WHERE id = ?`,
                [now, 'running', now, runId],
            )
        } else {
            runId = await window.$mapi.db.insert(
                `INSERT INTO task_run (created_at, updated_at, task_id, device_id, status, log, started_at) VALUES (?, ?, ?, ?, ?, ?, ?)`,
                [now, now, task.id, deviceIds.join(','), 'running', '', now],
            )
        }
    } catch (e) {
        releaseGate()
        logPanel.value?.printError(mapError(e))
        isRunning.value = false
        return
    }
    currentRunId = runId

    try {
        const controller = await runTaskPythonCode(task.code, deviceId, {
            projectId: task.id,
            preparing: () => {
                logPanel.value?.printSystem(t('task.runPreparing'))
            },
            started: () => {
                logPanel.value?.printSystem(t('task.runStarted'))
            },
            stdout: (data: string) => {
                logPanel.value?.printLogChunk(data)
            },
            stderr: (data: string) => {
                logPanel.value?.printErrorChunk(data)
            },
            success: async () => {
                logPanel.value?.printSystem(t('task.runSuccess'))
                isRunning.value = false
                runController = null
                releaseGate()
                if (runId) {
                    const plainLog = logPanel.value?.getPlainText() || ''
                    await window.$mapi.db.update(
                        `UPDATE task_run SET updated_at = ?, status = ?, log = ?, finished_at = ? WHERE id = ?`,
                        [new Date().toISOString(), 'success', plainLog, new Date().toISOString(), runId],
                    )
                }
                emit('done')
            },
            stopped: async () => {
                logPanel.value?.printSystem(t('task.runStopped'))
                isRunning.value = false
                runController = null
                releaseGate()
                if (runId) {
                    const plainLog = logPanel.value?.getPlainText() || ''
                    await window.$mapi.db.update(
                        `UPDATE task_run SET updated_at = ?, status = ?, log = ?, finished_at = ? WHERE id = ?`,
                        [new Date().toISOString(), 'failed', plainLog, new Date().toISOString(), runId],
                    )
                }
                emit('done')
            },
            error: async (msg: string) => {
                logPanel.value?.printError(t('task.runFailed') + ': ' + msg)
                missingDeps.value = await taskMissingDependencies(task.id)
                isRunning.value = false
                runController = null
                releaseGate()
                if (runId) {
                    const plainLog = logPanel.value?.getPlainText() || ''
                    await window.$mapi.db.update(
                        `UPDATE task_run SET updated_at = ?, status = ?, log = ?, finished_at = ? WHERE id = ?`,
                        [new Date().toISOString(), 'failed', plainLog, new Date().toISOString(), runId],
                    )
                }
                emit('done')
            },
            deviceIds,
            env: {
                LINKANDROID_TASK_ID: `${task.id}`,
                LINKANDROID_TASK_NAME: task.name,
            },
        })
        runController = controller
    } catch (e) {
        isRunning.value = false
        releaseGate()
        logPanel.value?.printError(mapError(e))
        missingDeps.value = await taskMissingDependencies(task.id)
        if (runId) {
            const plainLog = logPanel.value?.getPlainText() || ''
            await window.$mapi.db
                .update(`UPDATE task_run SET updated_at = ?, status = ?, log = ?, finished_at = ? WHERE id = ?`, [
                    new Date().toISOString(),
                    'failed',
                    plainLog,
                    new Date().toISOString(),
                    runId,
                ])
                .catch(() => {})
        }
        emit('done')
    }
}

const doInstallDeps = async () => {
    const task = currentTask
    if (!task || !missingDeps.value.length) return
    installingDeps.value = true
    try {
        const result = await window.$mapi.pyenv.install([...missingDeps.value])
        if (!result.ok) {
            logPanel.value?.printError(t('task.depsInstallFailed'))
            return
        }
        logPanel.value?.printSystem(t('task.depsInstallDone'))
        missingDeps.value = []
        await doRun(task)
    } finally {
        installingDeps.value = false
    }
}

const doRun = async (task: {
    id: number
    uuid?: string
    name: string
    code: string
    language: string
    requirement?: string
    description?: string
    device_ids?: string
    run_on_all_devices?: number
    auto_repair?: number
}) => {
    currentRunId = null
    historyTaskUuid.value = task.uuid || ''
    await runTaskInternal(task)
}

/**
 * 定时任务失败后展示失败日志与运行历史。
 */
const doRunFromScheduledFailure = async (
    task: {
        id: number
        uuid?: string
        name: string
        code: string
        language: string
        requirement?: string
        description?: string
        device_ids?: string
        run_on_all_devices?: number
        auto_repair?: number
    },
    failure: {runId?: number | string | null; deviceId?: string; deviceIds?: string[]; log?: string},
) => {
    currentRunId = failure.runId ?? null
    historyTaskUuid.value = task.uuid || ''
    currentTask = task
    taskName.value = task.name
    isRunning.value = false
    visible.value = true
    await nextTick()
    logPanel.value?.clear()
    logPanel.value?.printSystem(t('task.scheduledFailedDetected'))
    if (failure.log) logPanel.value?.printError(failure.log)
}

const doShowHistory = () => {
    if (!historyTaskUuid.value || !currentTask) return
    historyDialog.value?.show({
        uuid: historyTaskUuid.value,
        name: currentTask.name,
    })
}

const onHistoryRestored = (code: string) => {
    if (currentTask) currentTask.code = code
    emit('done')
}

const doClose = () => {
    if (isRunning.value) {
        doStopRun()
    }
    visible.value = false
    currentTask = null
}

defineExpose({doRun, doRunFromScheduledFailure, doClose})
</script>

<template>
    <a-modal v-model:visible="visible" width="min(800px, 95vw)" :footer="false" title-align="start" draggable>
        <template #title>
            <div class="font-bold flex items-center gap-2">
                <i-lucide-play class="text-blue-500" />
                {{ $t('task.runLog') }}
                <span class="text-sm font-normal text-gray-400 ml-1">- {{ taskName }}</span>
            </div>
        </template>
        <div class="-mx-5 -my-6 flex flex-col" style="min-height: 300px; max-height: calc(80vh - 100px)">
            <div class="flex-1 flex flex-col p-5 overflow-hidden">
                <LogPanel
                    ref="logPanel"
                    :title="$t('task.runLog')"
                    :empty-text="$t('task.noLog')"
                    :running="isRunning"
                    text-size="sm"
                    class="rounded-lg overflow-hidden"
                />
            </div>
            <div class="flex items-center justify-end gap-2 px-5 pb-4 shrink-0">
                <a-button v-if="historyTaskUuid" @click="doShowHistory">
                    <template #icon><i-lucide-history /></template>
                    {{ $t('task.history.title') }}
                </a-button>
                <a-button
                    v-if="missingDeps.length && !isRunning"
                    type="primary"
                    :loading="installingDeps"
                    @click="doInstallDeps"
                >
                    <template #icon><i-lucide-package-plus /></template>
                    {{ t('task.depsInstallButton') }}（{{ missingDeps.join(', ') }}）
                </a-button>
                <a-button v-if="queuedWaitRunId" status="warning" @click="doCancelQueued">
                    <template #icon><i-lucide-circle-slash /></template>
                    {{ $t('task.queuedCancel') }}
                </a-button>
                <a-button v-if="isRunning && !queuedWaitRunId" status="danger" @click="doStopRun">
                    <template #icon><i-lucide-circle-pause /></template>
                    {{ $t('task.stop') }}
                </a-button>
                <a-button @click="doClose">
                    {{ $t('task.runCancel') }}
                </a-button>
            </div>
        </div>
        <TaskHistoryDialog ref="historyDialog" @restored="onHistoryRestored" />
    </a-modal>
</template>
