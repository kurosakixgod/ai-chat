<script setup lang="ts">
import { GoogleGenAI } from '@google/genai'
import { PlusIcon, ArrowUpIcon } from 'lucide-vue-next'
import { Separator } from 'reka-ui'
import {
  InputGroup,
  InputGroupAddon,
  InputGroupButton,
  InputGroupTextarea,
} from '@/components/ui/input-group'
import { MODEL_NAME } from './lib/constants'
import { ref, computed } from 'vue'
import { marked } from 'marked'
import { Loader } from '../ui/loader'

const prompt = ref('')
const answer = ref('')
const isLoading = ref(false)

const parsedAnswer = computed(() => {
  if (!answer.value) return ''
  return marked(answer.value, { breaks: true })
})

const ai = new GoogleGenAI({ apiKey: import.meta.env.VITE_GOOGLE_API_KEY })

async function sendPrompt() {
  isLoading.value = true
  const currentPrompt = prompt.value
  prompt.value = ''

  const response = await ai.models.generateContentStream({
    model: MODEL_NAME,
    contents: `Добавляй смайлики иногда в ответ. Вот вопрос: ${currentPrompt}`,
  })

  

  isLoading.value = false

  for await (const chunk of response) {
    answer.value += chunk.text
  }
}
</script>

<template>
  <div class="min-h-screen w-2xl mx-auto pb-24">
    <div class="p-4 flex flex-col gap-4 items-center">
      <h1 class="text-2xl font-bold">Chat</h1>
      <div
        v-if="answer"
        class="flex flex-col gap-4 prose prose-invert max-w-none w-full"
        v-html="parsedAnswer"
      ></div>
      <Loader v-if="isLoading" />
    </div>

    <div class="fixed bottom-0 left-0 right-0 p-4 bg-background border-t border-border">
      <div class="w-2xl mx-auto">
        <InputGroup @keydown.enter.prevent="sendPrompt" class="w-full">
          <InputGroupTextarea class=" text-8xl" placeholder="Ask, Search or Chat..." v-model="prompt" />
          <InputGroupAddon align="inline-end">
            <InputGroupButton variant="outline" class="rounded-full" size="icon-xs">
              <PlusIcon class="size-4" />
            </InputGroupButton>
            <Separator orientation="vertical" class="h-4!" />
            <InputGroupButton
              variant="default"
              class="rounded-full cursor-pointer hover:bg-primary/80"
              size="icon-xs"
              @click="sendPrompt"
            >
              <ArrowUpIcon class="size-4 hover:scale-110" />
            </InputGroupButton>
          </InputGroupAddon>
        </InputGroup>
      </div>
    </div>
  </div>
</template>

<style scoped>
:deep(.prose strong),
:deep(.prose b) {
  font-size: 1.2em;
  font-weight: 700;
}
</style>
