<template>
  <div class="h-full overflow-auto" v-html="html"></div>
  <UseClipboard v-slot="{ copy, copied }" :key="activeTab" :source="code">
    <UButton
      :icon="copied ? 'lucide:copy-check' : 'lucide:copy'"
      class="absolute top-4 right-4 sm:top-6 sm:right-6"
      @click="copy()"
    />
  </UseClipboard>
</template>

<script lang="ts" setup>
import vue from '@shikijs/langs/vue'
import vitesseDark from '@shikijs/themes/vitesse-dark'
import { UseClipboard } from '@vueuse/components'
import { createHighlighterCore } from 'shiki/core'
import { createJavaScriptRegexEngine } from 'shiki/engine/javascript'
import { ref, watch } from 'vue'

const props = defineProps<{
  activeTab: string
  code: string
}>()
const html = ref('')

watch(
  () => props.code,
  async v => {
    const core = await createHighlighterCore({
      engine: createJavaScriptRegexEngine(),
      langs: [vue],
      themes: [vitesseDark]
    })
    html.value = core.codeToHtml(v, {
      lang: 'vue',
      theme: 'vitesse-dark'
    })
  },
  { immediate: true }
)
</script>

<style scoped>
:deep(.shiki) {
  min-height: 100%;
}
</style>
