<template>
  <div
    class="bg-default fixed inset-0 z-10 flex flex-col gap-4 p-4 sm:gap-6 sm:p-6"
  >
    <div class="flex items-center justify-between">
      <USkeleton v-if="loading" class="h-10 w-80" />
      <UTabs
        v-else
        v-model="activeTab"
        :content="false"
        :items="items"
        class="w-fit"
      />
      <UButton @click="onClose">关闭</UButton>
    </div>
    <div
      class="border-muted bg-muted relative grow overflow-hidden rounded-lg border"
    >
      <div
        v-if="activeTab === 'preview'"
        class="relative flex h-full items-center justify-center"
      >
        <RouterView />
      </div>
      <!-- 如果当前 tab 不是 preview，那么 code 一定获取到了 -->
      <template v-else>
        <Shiki
          :active-tab="activeTab"
          :code="
            activeTab === 'html'
              ? code.html
              : activeTab === 'css'
                ? code.css || ''
                : code.js || ''
          "
        />
      </template>
    </div>
  </div>
</template>

<script setup lang="ts">
import type { TabsItem } from '@nuxt/ui'
import { onMounted, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'

import Shiki from '@/components/preview/Shiki.vue'
import { useListStore } from '@/store'

const loading = ref(true)
const route = useRoute()
const router = useRouter()
const { listMap } = useListStore()
const detail = listMap[route.path.split('/').pop() as string]
const rawItems = [
  {
    label: '预览',
    value: 'preview' as const,
    icon: 'lucide:eye'
  },
  {
    label: 'HTML',
    value: 'html' as const,
    icon: 'logos:html-5'
  },
  {
    label: 'CSS',
    value: 'css' as const,
    icon: 'logos:css'
  },
  {
    label: 'JS',
    value: 'js' as const,
    icon: 'logos:javascript'
  }
]
const activeTab = ref<(typeof rawItems)[number]['value']>('preview')
const code = ref<{ html: string; css?: string; js?: string }>({
  html: '',
  css: '',
  js: ''
})
const items = ref<TabsItem[]>([])

const onClose = () => {
  router.replace('/')
}

onMounted(async () => {
  const response = await fetch(`/code/${detail.id}.json`)
  const data = await response.json()
  const { js, css } = data
  code.value = data
  items.value =
    js && css
      ? rawItems
      : css
        ? rawItems.filter(item => item.value !== 'js')
        : js
          ? rawItems.filter(item => item.value !== 'css')
          : rawItems.filter(item => item.value !== 'js' && item.value !== 'css')
  loading.value = false
})
</script>
