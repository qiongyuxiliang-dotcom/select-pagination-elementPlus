<template>
  <div v-loading="loading" style="width: 100%">
    <el-select
      :model-value="modelValue"
      @update:model-value="updateValue"
      v-bind="$attrs"
      :popper-class="mergedPopperClass"
      :remote-method="remoteMethod"
      :filterable="true"
      :remote="isRemote"
      @visible-change="handleVisibleChange"
      @compositionstart="isComposing = true"
      @compositionend="compositionEnd"
      clearable
      remote-show-suffix
    >
      <el-option
        v-for="item in options"
        :key="item[valueField] ?? item.id"
        :label="item[labelField]"
        :value="item[valueField]"
        :disabled="item.disabled"
      />
      <div :id="footerSentinelId">
        <slot
          name="footer"
          :loading="loading"
          :has-more="hasMore"
          :options="options"
          :load-more="loadMore"
        >
          <template v-if="canLoadMore && options.length > 0">
            <div v-if="loading" class="loading-more">加载中...</div>
            <div v-else-if="!hasMore" class="no-more">没有更多数据</div>
            <div v-else class="more-hint" @click="loadMore">
              <span class="more-text">点击或下拉加载更多</span>
            </div>
          </template>
        </slot>
      </div>
    </el-select>
  </div>
</template>

<script setup lang="ts">
import {
  computed,
  getCurrentInstance,
  nextTick,
  onBeforeUnmount,
  onMounted,
  PropType,
  ref,
  useAttrs,
  watch
} from 'vue'
import { isEqual } from 'lodash-es'

type CacheEntry = Readonly<{
  options: any[]
  currentPage: number
  hasMore: boolean
  keyword: string
}>

type ApiParams = Record<string, any>
type ApiFunction = (params: ApiParams) => any
type ApiFactory = () => ApiFunction | Promise<ApiFunction>
type ApiProp = ApiFunction | ApiFactory
type ParamsSource = ApiParams | (() => ApiParams)
type DetailApiFunction = (value: any) => any

const globalCacheMap = new Map<string, CacheEntry>()

const props = defineProps({
  isRemote: { type: Boolean, default: true },
  modelValue: {
    type: [String, Number, Array] as PropType<string | number | Array<any>>,
    default: ''
  },
  api: { type: Function as PropType<ApiProp>, required: false },
  apiAsync: { type: Boolean, default: false },
  params: {
    type: [Object, Function] as PropType<ParamsSource>,
    default: () => ({})
  },
  labelField: { type: String, default: 'label' },
  valueField: { type: String, default: 'value' },
  pageSize: { type: Number, default: 10 },
  pageKey: { type: String, default: 'page' },
  sizeKey: { type: String, default: 'size' },
  keyword: { type: String, default: 'name' },
  responsePath: { type: String, default: 'data.data' },
  enableCache: { type: Boolean, default: true },
  cacheKey: { type: String, default: '' },
  changeDetail: { type: Boolean, default: false },
  detailApi: {
    type: Function as unknown as PropType<DetailApiFunction | null>,
    default: null
  },
  initOptions: { type: Array as PropType<any[]>, default: () => [] },
  popperClass: { type: String, default: '' },
  footerSentinelId: { type: String, default: '' }
})
const emit = defineEmits(['update:modelValue', 'change', 'change-detail'])
const attrs = useAttrs()

const instanceId = getCurrentInstance()?.uid ?? Date.now()
const basePopperClass = 'select-pagination-popper'
const footerSentinelId = computed(
  () => props.footerSentinelId || `select-pagination-footer-${instanceId}`
)
const attrPopperClass = computed(() => {
  const raw = (attrs as any)['popper-class'] ?? (attrs as any).popperClass
  return typeof raw === 'string' ? raw : ''
})
const mergedPopperClass = computed(() => {
  return [attrPopperClass.value, props.popperClass, basePopperClass].filter(Boolean).join(' ')
})

const updateValue = (val: any) => {
  isUserSelection.value = true
  emit('update:modelValue', val)
  emit('change', val)
  if (val && props.changeDetail) {
    let detail: any = null
    if (Array.isArray(val)) {
      detail = options.value.filter((item) => {
        return val.find((ele) => item[valueField.value] === ele)
      })
    } else {
      detail = options.value.find((item) => item[valueField.value] === val)
    }
    emit('change-detail', detail)
  }
}

const options = ref<any[]>([])
const loading = ref(false)
const hasMore = ref(true)
const currentPage = ref(1)
const keyword = ref('')
const hasLoadedDetail = ref(false)
const isUserSelection = ref(false)

const cacheMap = globalCacheMap

const getCacheKey = () => {
  if (props.cacheKey) {
    return props.cacheKey
  }
  const apiName = props?.api?.name || 'anonymous'
  const paramsStr = JSON.stringify(props.params)
  return `${apiName}_${btoa(paramsStr)}`
}

const saveCache = () => {
  if (!props.enableCache) return
  const key = getCacheKey()
  cacheMap.set(key, {
    options: [...options.value],
    currentPage: currentPage.value,
    hasMore: hasMore.value,
    keyword: keyword.value
  })
}

const restoreCache = () => {
  if (!props.enableCache) return false
  const key = getCacheKey()
  const cached = cacheMap.get(key)
  if (cached) {
    options.value = [...cached.options]
    currentPage.value = cached.currentPage
    hasMore.value = cached.hasMore
    keyword.value = cached.keyword
    return true
  }
  return false
}

const clearCache = () => {
  if (!props.enableCache) return
  const key = getCacheKey()
  cacheMap.delete(key)
}

const labelField = computed(() => props.labelField)
const valueField = computed(() => props.valueField)

const getNestedValue = (obj: any, path: string) => {
  return path.split('.').reduce((prev, curr) => {
    if (prev == null) return undefined
    return prev[curr]
  }, obj as any)
}

const canLoadMore = computed(() => props.isRemote && typeof props.api === 'function')

let scrollContainerEl: HTMLElement | null = null
let intersectionObserver: IntersectionObserver | null = null

const disconnectObserver = () => {
  if (intersectionObserver) {
    intersectionObserver.disconnect()
    intersectionObserver = null
  }
  scrollContainerEl = null
}

const getScrollParent = (el: HTMLElement | null) => {
  if (!el) return null
  let current: HTMLElement | null = el.parentElement
  while (current) {
    const style = window.getComputedStyle(current)
    const overflowY = style.overflowY
    const canScroll =
      (overflowY === 'auto' || overflowY === 'scroll' || overflowY === 'overlay') &&
      current.scrollHeight > current.clientHeight
    if (canScroll) return current
    current = current.parentElement
  }
  return null
}

const setupInfiniteObserver = async () => {
  disconnectObserver()
  if (!canLoadMore.value) return
  await nextTick()

  const sentinel = document.getElementById(footerSentinelId.value) as HTMLElement | null
  if (!sentinel) return

  scrollContainerEl = getScrollParent(sentinel)

  intersectionObserver = new IntersectionObserver(
    (entries) => {
      const entry = entries[0]
      if (!entry?.isIntersecting) return
      if (!canLoadMore.value) return
      if (loading.value) return
      if (!hasMore.value) return
      loadData()
    },
    {
      root: scrollContainerEl,
      rootMargin: '0px 0px 120px 0px',
      threshold: 0
    }
  )

  intersectionObserver.observe(sentinel)
}

const resetState = (keepInitOptions = true) => {
  options.value =
    keepInitOptions && props.initOptions && props.initOptions.length > 0 ? [...props.initOptions] : []
  currentPage.value = 1
  hasMore.value = true
  keyword.value = ''
  loading.value = false
}

const loadData = async (isReset = false) => {
  if (loading.value) return

  let scrollPosition = 0

  if (!isReset) {
    if (scrollContainerEl) {
      scrollPosition = scrollContainerEl.scrollTop
    }
  }

  if (isReset) {
    options.value = []
    currentPage.value = 1
    hasMore.value = true
    clearCache()
  }

  loading.value = true

  try {
    const resolvedParams =
      typeof props.params === 'function' ? props.params() : (props.params as ApiParams)
    const params: ApiParams = {
      ...(resolvedParams || {}),
      [props.pageKey]: currentPage.value,
      [props.sizeKey]: props.pageSize,
      [props.keyword]: keyword.value
    }
    if (!props.api) return

    const requestApi = props.apiAsync ? await (props.api as ApiFactory)() : (props.api as ApiFunction)
    const res = await requestApi(params)

    const responseData = getNestedValue(res, props.responsePath)

    if (responseData) {
      const content = responseData.content ?? []
      const totalElements = responseData.totalElements ?? 0
      const originalLength = options.value.length

      if (isReset) {
        options.value = content || []
      } else {
        const deduplicatedContent = deduplicateOptions(content || [])
        options.value = [...options.value, ...deduplicatedContent]
      }

      hasMore.value = options.value.length < totalElements

      if (hasMore.value) {
        currentPage.value++
      }

      saveCache()

      if (!isReset && scrollContainerEl && originalLength > 0) {
        await nextTick()
        requestAnimationFrame(() => {
          if (scrollContainerEl) {
            scrollContainerEl.scrollTop = scrollPosition
          }
        })
      }
    } else {
      console.error('响应数据格式不正确', res)
    }
  } catch (error) {
    console.error('加载数据失败', error)
  } finally {
    loading.value = false
  }
}

const isComposing = ref(false)

const remoteMethod = (query: string) => {
  if (isComposing.value) return
  if (keyword.value === query) return
  keyword.value = query
  loadData(true)
}

const handleVisibleChange = (visible: boolean) => {
  if (visible) {
    const cacheRestored = restoreCache()

    if (!cacheRestored && options.value.length === 0) {
      loadData(true)
    }

    setupInfiniteObserver()
  } else {
    disconnectObserver()
  }
}

const loadEchoData = async () => {
  const hasPropsModelValue = Array.isArray(props.modelValue)
    ? props.modelValue.length > 0
    : !!props.modelValue
  if (!props.detailApi || !hasPropsModelValue || hasLoadedDetail.value) return
  try {
    loading.value = true
    let echoData: any[] = []

    if (Array.isArray(props.modelValue)) {
      for (const value of props.modelValue) {
        if (value) {
          const res = await props.detailApi(value)
          if (res && res.data) {
            echoData.push(res.data)
          }
        }
      }
    } else {
      const res = await props.detailApi(props.modelValue)
      let data = res
      while (data && !data.id && data.data) {
        data = data.data
      }
      if (data && data.id) {
        echoData = [data]
      }
    }
    if (echoData.length > 0) {
      options.value = [...echoData, ...options.value]
    }
    hasLoadedDetail.value = true
  } catch (error) {
    console.error('加载回显数据失败', error)
  } finally {
    loading.value = false
  }
}

const deduplicateOptions = (newOptions: any[]) => {
  const existingIds = new Set(options.value.map((item) => item[valueField.value]))
  return newOptions.filter((item) => !existingIds.has(item[valueField.value]))
}

const init = async () => {
  if (props.initOptions && props.initOptions.length > 0) {
    options.value = [...props.initOptions]
  }

  const cacheRestored = restoreCache()

  if (!cacheRestored) {
    await loadEchoData()

    if (props.modelValue && options.value.length === 0) {
      await loadData(true)
    }
  }
}

onMounted(() => {
  init()
})

watch(
  () => props.api,
  (newApi, oldApi) => {
    if (newApi !== oldApi) {
      resetState(true)
      clearCache()
      if (oldApi && !newApi) {
        emit('update:modelValue', '')
        emit('change', '')
      }
      if (props.modelValue && newApi) {
        loadData(true)
      }
    }
  },
  { immediate: false }
)

watch(
  () => props.params,
  (newVal, oldVal) => {
    if (isEqual(newVal, oldVal)) {
      return
    }
    clearCache()
    if (props.initOptions && props.initOptions.length > 0) {
      options.value = [...props.initOptions]
    }
    loadData(true)
    if (attrs.multiple) {
      updateValue([])
    } else {
      updateValue('')
    }
  },
  { deep: true }
)

watch(
  () => props.modelValue,
  async (newVal, oldVal) => {
    if (newVal && newVal !== oldVal && props.detailApi && !isUserSelection.value) {
      await loadEchoData()
    }
    if (isUserSelection.value) {
      isUserSelection.value = false
    }
  },
  { immediate: false }
)

const loadMore = () => {
  if (!loading.value && hasMore.value) {
    loadData()
  }
}
const compositionEnd = () => {
  if (isComposing.value) {
    isComposing.value = false
  }
}

watch(
  () => props.initOptions,
  (newOptions) => {
    if (newOptions && newOptions.length > 0) {
      const existingIds = new Set(options.value.map((item: any) => item[valueField.value]))
      const filteredNewOptions = newOptions.filter(
        (item: any) => !existingIds.has(item[valueField.value])
      )
      options.value = [...filteredNewOptions, ...options.value]
    }
  },
  { immediate: true, deep: true }
)
const setOptions = (newOptions: any[]) => {
  options.value = [...newOptions]
}
const setPage = (page: number) => {
  currentPage.value = page
}

defineExpose({
  loadData,
  clearCache,
  restoreCache,
  updateValue,
  loadEchoData,
  options,
  currentPage,
  setPage,
  setOptions
})

onBeforeUnmount(() => {
  disconnectObserver()
})
</script>

<style scoped>
.loading-more,
.no-more,
.more-hint {
  padding: 8px 0;
  font-size: 12px;
  color: #909399;
  text-align: center;
  background-color: white;
  border-top: rgba(144, 147, 153, 0.1) solid 1px;
}

.more-hint {
  font-size: 12px;
  color: #409eff;
  cursor: pointer;
  transition: background-color 0.3s;
}

.more-hint:hover {
  background-color: #f5f7fa;
}

.more-text {
  display: inline-block;
  padding: 2px 0;
}

:deep(.select-pagination-popper .el-scrollbar__wrap) {
  max-height: 274px;
  overflow: auto;
  scroll-behavior: smooth;
  transition: height 0.2s ease;
}

:deep(.select-pagination-popper .el-scrollbar__view) {
  padding-bottom: 8px;
}
</style>

