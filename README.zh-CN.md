# SelectPagination（Element Plus）

[English](./README.md)

`SelectPagination` 是一个基于 Vue 3 + Element Plus 的 `<el-select>` 封装组件，支持远程搜索 + 分页加载（无限滚动/触底加载），并提供可选缓存与回显能力（detailApi）。

## 特性

- 远程搜索 + 分页（`api`, `pageKey`, `sizeKey`, `keyword`, `responsePath`）
- 使用 `IntersectionObserver` 实现触底加载（不绑定 scroll 事件 / 不依赖 Element Plus 内部 class）
- 可选缓存（`enableCache`, `cacheKey`）
- 可选回显（`detailApi`）
- 支持单选 / 多选
- `footer` slot 可完全自定义“加载中/没有更多/加载更多”

## 环境要求

- Vue 3
- Element Plus

## 安装

把 `YOUR_PACKAGE_NAME` 替换成你发布到 npm 的包名。

```bash
npm i YOUR_PACKAGE_NAME
```

## 基础使用

```vue
<template>
  <SelectPagination v-model="value" :api="fetchUsers" placeholder="输入关键词搜索" />
</template>

<script setup lang="ts">
import { ref } from 'vue'
import SelectPagination from 'YOUR_PACKAGE_NAME'

const value = ref('')

const fetchUsers = async (params: any) => {
  // params = { page, size, name, ...你额外的 params }
  // 必须在 responsePath（默认：data.data）对应的位置返回 { content, totalElements }
  return {
    data: {
      data: {
        content: [
          { id: 'u-1', label: '用户 1', value: 'u-1' },
          { id: 'u-2', label: '用户 2', value: 'u-2' }
        ],
        totalElements: 2
      }
    }
  }
}
</script>
```

## 接口返回格式

默认 `responsePath = "data.data"`，该路径需要指向如下对象：

```ts
{
  content: any[]
  totalElements: number
}
```

如果你的后端返回结构不同，调整 `responsePath` 即可。

## Props

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| modelValue | `string \| number \| any[]` | `''` | v-model |
| isRemote | `boolean` | `true` | 是否启用 Element Plus 的 remote 模式（`:remote`） |
| api | `(params) => any` 或 `() => (params) => any` | - | 拉取列表数据的 API |
| apiAsync | `boolean` | `false` | 为 `true` 时，`api` 视为工厂函数（`() => apiFn`） |
| params | `object \| () => object` | `{}` | 额外查询参数（会合并进请求参数） |
| labelField | `string` | `'label'` | label 字段名 |
| valueField | `string` | `'value'` | value 字段名 |
| pageSize | `number` | `10` | 每页数量 |
| pageKey | `string` | `'page'` | 页码参数名 |
| sizeKey | `string` | `'size'` | 每页大小参数名 |
| keyword | `string` | `'name'` | 搜索关键词参数名 |
| responsePath | `string` | `'data.data'` | 响应中 `{ content, totalElements }` 的路径 |
| enableCache | `boolean` | `true` | 是否启用缓存 |
| cacheKey | `string` | `''` | 缓存命名空间；为空时由 `api.name + params` 生成 |
| changeDetail | `boolean` | `false` | 是否在 change 时额外返回选中项详情 |
| detailApi | `(value) => any` | `null` | 回显用详情接口（通过 value 拉取对应 option 数据） |
| initOptions | `any[]` | `[]` | 初始 options，会合并进 options 列表 |
| popperClass | `string` | `''` | 额外 popper class（组件样式基于 `select-pagination-popper` 作用域） |
| footerSentinelId | `string` | `''` | 自定义 footer sentinel 的 DOM id（用于触底加载定位） |

## 事件

| 事件 | 参数 | 说明 |
| --- | --- | --- |
| update:modelValue | `any` | v-model 更新 |
| change | `any` | 选中值变化 |
| change-detail | `any \| any[] \| null` | `changeDetail = true` 时返回选中项详情（单选/多选） |

## Slots

### footer

slot 参数：

- `loading`: `boolean`
- `hasMore`: `boolean`
- `options`: `any[]`
- `loadMore`: `() => void`

示例：

```vue
<SelectPagination v-model="value" :api="fetchUsers" footer-sentinel-id="user-select-footer">
  <template #footer="{ loading, hasMore, loadMore }">
    <div v-if="loading" style="padding: 8px 0; text-align: center">加载中...</div>
    <div v-else-if="!hasMore" style="padding: 8px 0; text-align: center">没有更多了</div>
    <div v-else style="padding: 8px 0; text-align: center; cursor: pointer" @click="loadMore">
      点击加载更多
    </div>
  </template>
</SelectPagination>
```

## 暴露方法（ref）

通过组件 ref 访问：

- `loadData(isReset?: boolean)`
- `clearCache()`
- `restoreCache()`
- `updateValue(val)`
- `loadEchoData()`
- `setPage(page: number)`
- `setOptions(options: any[])`
- `options`（ref）
- `currentPage`（ref）

