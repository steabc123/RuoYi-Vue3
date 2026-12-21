<template>
  <div class="app-container">
    <!-- 查询条件 -->
    <el-form :model="queryParams" ref="queryRef" :inline="true" label-width="68px">
      <el-form-item label="名称" prop="planName">
        <el-input
          v-model="queryParams.planName"
          placeholder="请输入"
          clearable
          @keyup.enter="handleQuery"
        />
      </el-form-item>
      <el-form-item label="状态" prop="status">
        <el-select v-model="queryParams.status" placeholder="请选择" style="width: 200px" clearable>
          <el-option
            v-for="dict in nursing_plan_status"
            :key="dict.value"
            :label="dict.label"
            :value="dict.value"
          />
        </el-select>
      </el-form-item>
      <el-form-item>
        <el-button @click="resetQuery">重置</el-button>
        <el-button type="primary" @click="handleQuery">搜索</el-button>
      </el-form-item>
    </el-form>

    <el-row :gutter="10" class="mb8" justify="end">
      <el-col :span="1.5">
        <el-button
          type="primary"
          icon="Plus"
          @click="handleAdd"
          v-hasPermi="['nursing:plan:add']"
        >新增护理计划</el-button>
      </el-col>
    </el-row>

    <el-table v-loading="loading" :data="planList">
      <el-table-column label="序号" type="index" align="center" width="70" />
      <el-table-column label="名称" align="center" prop="planName" min-width="160" />
      <el-table-column label="创建时间" align="center" prop="createTime" width="180">
        <template #default="scope">
          <span>{{ parseTime(scope.row.createTime, '{y}-{m}-{d} {h}:{i}:{s}') }}</span>
        </template>
      </el-table-column>
      <el-table-column label="状态" align="center" prop="status" width="100">
        <template #default="scope">
          <el-tag v-if="Number(scope.row.status) === 1" type="success">启用</el-tag>
          <el-tag v-else type="danger">禁用</el-tag>
        </template>
      </el-table-column>
      <el-table-column label="操作" align="center" width="300" class-name="small-padding fixed-width">
        <template #default="scope">
          <el-button link type="primary" icon="Edit" @click="handleUpdate(scope.row)" v-hasPermi="['nursing:plan:edit']">修改</el-button>
          <el-button link type="primary" icon="Delete" @click="handleDelete(scope.row)" v-hasPermi="['nursing:plan:remove']">删除</el-button>
          <el-button link type="primary" icon="View" @click="handleView(scope.row)">查看</el-button>
          <el-button v-if="Number(scope.row.status) === 1" link type="warning" icon="CircleClose" @click="handleStatusChange(scope.row)" v-hasPermi="['nursing:plan:edit']">禁用</el-button>
          <el-button v-else link type="success" icon="CircleCheck" @click="handleStatusChange(scope.row)" v-hasPermi="['nursing:plan:edit']">启用</el-button>
        </template>
      </el-table-column>
    </el-table>

    <pagination
      v-show="total>0"
      :total="total"
      v-model:page="queryParams.pageNum"
      v-model:limit="queryParams.pageSize"
      @pagination="getList"
    />

    <!-- 新建 / 修改 / 查看护理计划对话框 -->
    <el-dialog :title="title" v-model="open" width="1000px" append-to-body :close-on-click-modal="false">
      <el-form ref="planRef" :model="form" :rules="rules" label-width="150px" :disabled="readonly">
        <el-row>
          <el-col :span="24">
            <el-form-item style="width: 700px" label="护理计划名称" prop="planName">
              <el-input v-model="form.planName" placeholder="请输入" maxlength="10" show-word-limit />
            </el-form-item>
          </el-col>
          <el-col :span="24">
            <el-form-item label="状态" prop="status">
              <el-radio-group v-model="form.status">
                <el-radio v-for="opt in statusOptions" :key="opt.value" :value="opt.value">{{ opt.label }}</el-radio>
              </el-radio-group>
            </el-form-item>
          </el-col>
          <el-col :span="24">
            <el-form-item label="排序" prop="sortNo">
              <el-input-number v-model="form.sortNo" :min="0" :precision="0" controls-position="both" style="width: 200px" />
            </el-form-item>
          </el-col>
          <el-col :span="24">
            <el-form-item label="备注" prop="remark">
              <el-input
                v-model="form.remark"
                type="textarea"
                :rows="2"
                placeholder="请输入备注"
                maxlength="200"
                show-word-limit
                style="width: 700px"
              />
            </el-form-item>
          </el-col>
        </el-row>
      </el-form>

      <!-- 护理项目明细 -->
      <div class="plan-items">
        <div class="plan-items__label">护理项目</div>
        <div class="plan-items__body">
          <el-table :data="form.projectPlans" border size="small" class="plan-items__table">
            <el-table-column label="护理项目名称" min-width="170">
              <template #default="scope">
                <el-select
                  v-model="scope.row.projectId"
                  placeholder="请选择"
                  filterable
                  :disabled="readonly"
                  style="width: 100%"
                >
                  <el-option
                    v-for="item in projectOptions"
                    :key="item.value"
                    :label="item.label"
                    :value="item.value"
                  />
                </el-select>
              </template>
            </el-table-column>
            <el-table-column label="期望服务时间" min-width="160">
              <template #default="scope">
                <el-time-picker
                  v-model="scope.row.executeTime"
                  placeholder="请选择时间"
                  format="HH:mm"
                  value-format="HH:mm"
                  :disabled="readonly"
                  style="width: 100%"
                />
              </template>
            </el-table-column>
            <el-table-column label="执行周期" min-width="140">
              <template #default="scope">
                <el-select
                  v-model="scope.row.executeCycle"
                  placeholder="请选择"
                  :disabled="readonly"
                  style="width: 100%"
                >
                  <el-option
                    v-for="item in cycleOptions"
                    :key="item.value"
                    :label="item.label"
                    :value="item.value"
                  />
                </el-select>
              </template>
            </el-table-column>
            <el-table-column label="执行频次（次）" min-width="160">
              <template #default="scope">
                <el-input-number
                  v-model="scope.row.executeFrequency"
                  :min="1"
                  :max="99"
                  :precision="0"
                  controls-position="both"
                  :disabled="readonly"
                  style="width: 100%"
                />
              </template>
            </el-table-column>
            <el-table-column label="备注" min-width="150">
              <template #default="scope">
                <el-input
                  v-model="scope.row.remark"
                  placeholder="请输入备注"
                  maxlength="100"
                  :disabled="readonly"
                  style="width: 100%"
                />
              </template>
            </el-table-column>
            <el-table-column v-if="!readonly" label="操作" align="center" width="90">
              <template #default="scope">
                <el-button link type="primary" icon="Delete" @click="removeItem(scope.$index)">删除</el-button>
              </template>
            </el-table-column>
          </el-table>

          <div class="plan-items__footer">
            <span class="plan-items__tip">
              护理项目下拉数据：已加载 {{ planItemCount }} 项
              <template v-if="projectLoading">（下拉数据加载中…）</template>
              <template v-else>（来源：nursing/project/all）</template>
            </span>
            <el-button v-if="!readonly" type="primary" plain icon="Plus" @click="addItem">添加护理项目</el-button>
          </div>
        </div>
      </div>

      <template #footer>
        <div class="dialog-footer">
          <template v-if="readonly">
            <el-button @click="cancel">关 闭</el-button>
          </template>
          <template v-else>
            <el-button @click="cancel">取 消</el-button>
            <el-button type="primary" @click="submitForm">确 定</el-button>
          </template>
        </div>
      </template>
    </el-dialog>
  </div>
</template>

<script setup name="Plan">
import {useDict} from "@/utils/dict"
import { listPlan, getPlan, delPlan, addPlan, updatePlan } from "@/api/nursing/plan"
import { getProjectAll } from "@/api/nursing/project"

const { proxy } = getCurrentInstance()
const { nursing_plan_status } = useDict('nursing_plan_status')

const planList = ref([])
const open = ref(false)
const loading = ref(true)
const total = ref(0)
const title = ref("")
// 是否为查看模式（只读）
const readonly = ref(false)

// 护理项目下拉数据（来源：/nursing/project/all）
const projectOptions = ref([])
// 下拉数据是否正在加载
const projectLoading = ref(false)
// 正在进行的下拉数据请求，避免重复调用
let projectPromise = null
// 请求序号，用于丢弃过期响应，保证显示的始终是最新一次查询的结果
let projectReqId = 0

const data = reactive({
  form: {},
  queryParams: {
    pageNum: 1,
    pageSize: 10,
    planName: undefined,
    status: undefined,
  },
  rules: {
    planName: [
      { required: true, message: "护理计划名称不能为空", trigger: "blur" },
      { max: 10, message: "护理计划名称不能超过10个字符", trigger: "blur" }
    ],
    status: [
      { required: true, message: "状态不能为空", trigger: "change" }
    ],
    sortNo: [
      { required: true, message: "排序不能为空", trigger: "blur" }
    ],
  }
})

const { queryParams, form, rules } = toRefs(data)

/** 当前护理计划中已加载/已添加的护理项目数量（随明细增删实时更新） */
const planItemCount = computed(() => (form.value.projectPlans || []).length)

/** 执行周期：展示给用户的是中文，传递给后端的是 0/1/2 */
const cycleOptions = [
  { label: "每日", value: 0 },
  { label: "每周", value: 1 },
  { label: "每月", value: 2 }
]

/** 状态选项：优先取字典，字典不存在时使用默认值 */
const statusOptions = computed(() => {
  const dicts = nursing_plan_status.value || []
  if (dicts.length) {
    return dicts.map(dict => ({ label: dict.label, value: parseInt(dict.value) }))
  }
  return [{ label: "启用", value: 1 }, { label: "禁用", value: 0 }]
})

/** 护理计划明细在接口中可能使用的字段名 */
const ITEM_LIST_KEYS = ["projectPlans", "planItems", "items", "nursingItems", "planItemList", "detailList", "children"]

/** 查询护理计划列表 */
function getList() {
  loading.value = true
  listPlan(queryParams.value).then(response => {
    planList.value = response.rows
    total.value = response.total
    loading.value = false
  })
}

/** 取消按钮 */
function cancel() {
  open.value = false
  readonly.value = false
  reset()
}

/** 表单重置 */
function reset() {
  form.value = {
    id: null,
    planName: null,
    status: 1,
    sortNo: 0,
    remark: null,
    projectPlans: []
  }
  proxy.resetForm("planRef")
}

/** 搜索按钮操作 */
function handleQuery() {
  queryParams.value.pageNum = 1
  getList()
}

/** 重置按钮操作 */
function resetQuery() {
  proxy.resetForm("queryRef")
  handleQuery()
}

/** 新增按钮操作 */
function handleAdd() {
  reset()
  readonly.value = false
  open.value = true
  title.value = "新建护理计划"
  // 打开弹窗即加载护理项目下拉数据（强制刷新，保证是最新数据）
  loadProjectOptions(true)
}

/** 修改按钮操作 */
function handleUpdate(row) {
  reset()
  readonly.value = false
  openDetail(row.id, "修改护理计划")
}

/** 查看按钮操作 */
function handleView(row) {
  reset()
  readonly.value = true
  openDetail(row.id, "查看护理计划")
}

/** 加载计划详情（修改 / 查看共用） */
function openDetail(id, dialogTitle) {
  getPlan(id).then(response => {
    const detail = response.data || {}
    // 先加载护理项目下拉数据，保证下拉框能正确回显名称（强制刷新，保证是最新数据）
    loadProjectOptions(true).then(() => {
      form.value = {
        ...detail,
        id: detail.id,
        planName: detail.planName,
        status: detail.status === null || detail.status === undefined ? 1 : Number(detail.status),
        sortNo: detail.sortNo === null || detail.sortNo === undefined ? 0 : detail.sortNo,
        remark: detail.remark ?? null,
        projectPlans: extractItems(detail).map(normalizeItem)
      }
      open.value = true
      title.value = dialogTitle
    })
  })
}

/** 提取护理计划明细数组（兼容后端不同字段名） */
function extractItems(detail) {
  if (!detail) return []
  const key = ITEM_LIST_KEYS.find(k => Array.isArray(detail[k]))
  if (key) return detail[key]
  const fallback = Object.values(detail).find(v => Array.isArray(v))
  return Array.isArray(fallback) ? fallback : []
}

/** 归一化护理项目明细字段 */
function normalizeItem(raw) {
  const item = raw || {}
  return {
    id: item.id ?? null,
    planId: item.planId ?? null,
    projectId: matchProjectValue(item.projectId ?? item.nursingProjectId ?? item.project),
    // 期望服务时间
    executeTime: normalizeTime(item.executeTime ?? item.expectTime ?? item.expectedTime ?? item.serviceTime),
    // 执行周期 0每日 1每周 2每月
    executeCycle: normalizeCycle(item.executeCycle ?? item.cycle ?? item.period),
    // 执行频次
    executeFrequency: Number(item.executeFrequency ?? item.executeTimes ?? item.frequency ?? item.times ?? 1),
    // 备注
    remark: item.remark ?? ""
  }
}

/** 执行周期归一化：中文或数字统一转换为 0/1/2 */
function normalizeCycle(value) {
  if (value === null || value === undefined || value === "") return null
  const hit = cycleOptions.find(opt => opt.label === value || String(opt.value) === String(value))
  return hit ? hit.value : null
}

/** 期望服务时间归一化为 HH:mm */
function normalizeTime(value) {
  if (!value) return null
  const text = String(value)
  return text.length > 5 ? text.slice(0, 5) : text
}

/** 匹配下拉项的 value（处理后端返回数字、接口返回字符串的情况） */
function matchProjectValue(value) {
  if (value === null || value === undefined || value === "") return null
  const hit = projectOptions.value.find(opt => String(opt.value) === String(value))
  return hit ? hit.value : value
}

/** 查询所有护理项目（护理项目下拉数据）
 *  force 为 true 时强制重新查询（打开弹窗、点击添加护理项目时使用），
 *  并带上时间戳避免浏览器/代理缓存导致拿到旧数据 */
function loadProjectOptions(force = false) {
  // 已有请求在途且非强制刷新时，复用当前请求
  if (projectPromise && !force) return projectPromise
  const reqId = ++projectReqId
  projectLoading.value = true
  projectPromise = getProjectAll({ t: Date.now() }).then(response => {
    // 已有更新的请求发出，丢弃本次过期响应
    if (reqId !== projectReqId) return
    const list = Array.isArray(response.data)
      ? response.data
      : (response.data && (response.data.rows || response.data.list)) || []
    projectOptions.value = list
  }).catch(() => {
    if (reqId !== projectReqId) return
    projectOptions.value = []
  }).finally(() => {
    if (reqId !== projectReqId) return
    projectLoading.value = false
    projectPromise = null
  })
  return projectPromise
}

/** 添加护理项目 */
function addItem() {
  // 点击添加时，查询全部护理项目作为下拉数据（强制刷新，保证是最新数据）
  loadProjectOptions(true)
  form.value.projectPlans.push({
    id: null,
    planId: form.value.id,
    projectId: null,
    executeTime: currentTime(),
    executeCycle: cycleOptions[0].value,
    executeFrequency: 1,
    remark: ""
  })
}

/** 删除护理项目 */
function removeItem(index) {
  form.value.projectPlans.splice(index, 1)
}

/** 当前时间 HH:mm */
function currentTime() {
  const now = new Date()
  const pad = n => String(n).padStart(2, "0")
  return `${pad(now.getHours())}:${pad(now.getMinutes())}`
}

/**
 * 组装提交给后端的请求参数
 * 严格对应后端 NursingPlan / NursingProjectPlan 字段：
 * {
 *   id, planName, projectPlans: [{ executeCycle, executeFrequency, executeTime, planId, projectId, remark }], remark, sortNo, status
 * }
 */
function buildPayload() {
  const planId = form.value.id == null ? 0 : Number(form.value.id)
  return {
    // 计划id（新增时为 0，后端自增生成）
    id: planId,
    // 计划名称
    planName: form.value.planName,
    // 护理项目明细
    projectPlans: (form.value.projectPlans || []).map(item => ({
      // 执行周期 0天 1周 2月
      executeCycle: Number(item.executeCycle),
      // 执行频次
      executeFrequency: Number(item.executeFrequency),
      // 计划执行时间
      executeTime: item.executeTime,
      // 计划id
      planId: item.planId == null ? planId : Number(item.planId),
      // 项目id
      projectId: toIdValue(item.projectId),
      // 备注
      remark: item.remark ?? ""
    })),
    // 备注
    remark: form.value.remark ?? "",
    // 排序号
    sortNo: Number(form.value.sortNo ?? 0),
    // 状态（0：禁用，1：启用）
    status: Number(form.value.status ?? 0)
  }
}

/** 提交按钮 */
function submitForm() {
  proxy.$refs["planRef"].validate(valid => {
    if (!valid) return
    const items = form.value.projectPlans || []
    if (!items.length) {
      proxy.$modal.msgWarning("请至少添加一个护理项目")
      return
    }
    const invalidIndex = items.findIndex(item => {
      return !item.projectId || !item.executeTime || item.executeCycle === null || item.executeCycle === undefined || !item.executeFrequency
    })
    if (invalidIndex > -1) {
      proxy.$modal.msgWarning(`第 ${invalidIndex + 1} 行护理项目信息不完整，请完善后再提交`)
      return
    }
    const payload = buildPayload()
    if (form.value.id != null) {
      updatePlan(payload).then(() => {
        proxy.$modal.msgSuccess("修改成功")
        open.value = false
        getList()
      })
    } else {
      addPlan(payload).then(() => {
        proxy.$modal.msgSuccess("新增成功")
        open.value = false
        getList()
      })
    }
  })
}

/** id 转为数字类型 */
function toIdValue(value) {
  const num = Number(value)
  return Number.isNaN(num) ? value : num
}

/** 启用/禁用切换 */
function handleStatusChange(row) {
  const text = Number(row.status) === 1 ? "禁用" : "启用"
  proxy.$modal.confirm('确认要"' + text + '"护理计划"' + row.planName + '"吗？').then(function() {
    return updatePlan({ id: row.id, status: Number(row.status) === 1 ? 0 : 1 })
  }).then(() => {
    getList()
    proxy.$modal.msgSuccess(text + "成功")
  }).catch(() => {})
}

/** 删除按钮操作 */
function handleDelete(row) {
  proxy.$modal.confirm('是否确认删除护理计划"' + row.planName + '"的数据项？').then(function() {
    return delPlan(row.id)
  }).then(() => {
    getList()
    proxy.$modal.msgSuccess("删除成功")
  }).catch(() => {})
}

getList()
</script>

<style lang="scss" scoped>
.plan-items {
  display: flex;
  align-items: flex-start;
  margin-top: 4px;

  &__label {
    flex: 0 0 100px;
    padding-right: 12px;
    padding-top: 8px;
    text-align: right;
    font-weight: 500;
    color: var(--el-text-color-regular);
  }

  &__body {
    flex: 1;
    min-width: 0;
  }

  &__footer {
    display: flex;
    align-items: center;
    margin-top: 12px;
  }

  &__tip {
    margin-right: 12px;
    font-size: 13px;
    color: var(--el-color-success);
  }
}
</style>
