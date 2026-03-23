# SelectPagination (Element Plus)

[中文文档](./README.zh-CN.md)

`SelectPagination` is a Vue 3 + Element Plus `<el-select>` wrapper that supports remote search + paginated loading (infinite load) with optional cache and value echo (detail API).

## Features

- Remote search + pagination (`api`, `pageKey`, `sizeKey`, `keyword`, `responsePath`)
- Infinite loading via `IntersectionObserver` (no scroll listener / no Element Plus internal class dependency)
- Optional cache (`enableCache`, `cacheKey`)
- Optional “value echo” (`detailApi`)
- Supports single / multiple select
- Footer slot to fully customize “loading / no more / load more”

## Requirements

- Vue 3
- Element Plus

## Install

Replace `YOUR_PACKAGE_NAME` with your published npm package name.

```bash
npm i YOUR_PACKAGE_NAME
```

## Basic Usage

```vue
<template>
  <SelectPagination v-model="value" :api="fetchUsers" placeholder="Type to search" />
</template>

<script setup lang="ts">
import { ref } from 'vue'
import SelectPagination from 'YOUR_PACKAGE_NAME'

const value = ref('')

const fetchUsers = async (params: any) => {
  // params = { page, size, name, ...yourExtraParams }
  // Must return an object that contains { content, totalElements } at responsePath (default: data.data)
  return {
    data: {
      data: {
        content: [
          { id: 'u-1', label: 'User 1', value: 'u-1' },
          { id: 'u-2', label: 'User 2', value: 'u-2' }
        ],
        totalElements: 2
      }
    }
  }
}
</script>
```

## API Response Format

By default `responsePath = "data.data"`, which should point to an object like:

```ts
{
  content: any[]
  totalElements: number
}
```

If your backend returns a different shape, set `responsePath` accordingly.

## Props

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| modelValue | `string \| number \| any[]` | `''` | v-model |
| isRemote | `boolean` | `true` | Enables Element Plus remote mode (`:remote`) |
| api | `(params) => any` or `() => (params) => any` | - | Fetch list API |
| apiAsync | `boolean` | `false` | If `true`, treat `api` as a factory (`() => apiFn`) |
| params | `object \| () => object` | `{}` | Extra query params merged into request |
| labelField | `string` | `'label'` | Option label field |
| valueField | `string` | `'value'` | Option value field |
| pageSize | `number` | `10` | Page size |
| pageKey | `string` | `'page'` | Page number param key |
| sizeKey | `string` | `'size'` | Page size param key |
| keyword | `string` | `'name'` | Search keyword param key |
| responsePath | `string` | `'data.data'` | Path to `{ content, totalElements }` |
| enableCache | `boolean` | `true` | Cache options/paging/keyword |
| cacheKey | `string` | `''` | Cache namespace; if empty, generated from `api.name + params` |
| changeDetail | `boolean` | `false` | Emit selected option detail(s) |
| detailApi | `(value) => any` | `null` | Fetch option detail for echo |
| initOptions | `any[]` | `[]` | Initial options appended into options list |
| popperClass | `string` | `''` | Extra popper class (scoped styles rely on `select-pagination-popper`) |
| footerSentinelId | `string` | `''` | Custom sentinel element id for infinite loading |

## Events

| Event | Payload | Description |
| --- | --- | --- |
| update:modelValue | `any` | v-model update |
| change | `any` | same as Element Plus change |
| change-detail | `any \| any[] \| null` | selected option detail(s) when `changeDetail = true` |

## Slots

### footer

Slot props:

- `loading`: `boolean`
- `hasMore`: `boolean`
- `options`: `any[]`
- `loadMore`: `() => void`

Example:

```vue
<SelectPagination v-model="value" :api="fetchUsers" footer-sentinel-id="user-select-footer">
  <template #footer="{ loading, hasMore, loadMore }">
    <div v-if="loading" style="padding: 8px 0; text-align: center">Loading...</div>
    <div v-else-if="!hasMore" style="padding: 8px 0; text-align: center">No more</div>
    <div v-else style="padding: 8px 0; text-align: center; cursor: pointer" @click="loadMore">
      Click to load more
    </div>
  </template>
</SelectPagination>
```

## Exposed Methods

Access via template ref:

- `loadData(isReset?: boolean)`
- `clearCache()`
- `restoreCache()`
- `updateValue(val)`
- `loadEchoData()`
- `setPage(page: number)`
- `setOptions(options: any[])`
- `options` (ref)
- `currentPage` (ref)

