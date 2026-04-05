<script setup lang="ts">
import type { MobileNet } from '@tensorflow-models/mobilenet'

const imageInput = ref<File | null>(null)
const species = ref('')
const confidence = ref(0)
const rawLabel = ref('')
const isShowingResult = ref(false)
const previewUrl = ref('')
const errorMessage = ref('')
const isLoadingModel = ref(false)
const isPredicting = ref(false)

let model: MobileNet | null = null

const catKeywords = ['cat', 'kitten', 'tabby', 'siamese', 'persian']
const dogKeywords = [
  'dog',
  'puppy',
  'retriever',
  'terrier',
  'shepherd',
  'husky',
  'poodle',
  'beagle',
  'bulldog',
  'chihuahua',
  'labrador',
  'corgi',
  'dachshund',
  'spaniel'
]

const formatConfidence = computed(() => `${confidence.value.toFixed(2)}%`)

function extractFile(value: File | null): File | null {
  return value instanceof File ? value : null
}

function resetResult() {
  species.value = ''
  confidence.value = 0
  rawLabel.value = ''
  isShowingResult.value = false
  errorMessage.value = ''
}

async function ensureModelLoaded() {
  if (model) {
    return
  }

  isLoadingModel.value = true

  try {
    const tf = await import('@tensorflow/tfjs')
    const mobilenet = await import('@tensorflow-models/mobilenet')

    await tf.ready()
    try {
      await tf.setBackend('webgl')
      await tf.ready()
    } catch {
      // webgl backend may not be available in all environments.
    }

    model = await mobilenet.load({ version: 2, alpha: 1 })
  } finally {
    isLoadingModel.value = false
  }
}

function fileToImageElement(file: File): Promise<HTMLImageElement> {
  return new Promise((resolve, reject) => {
    const reader = new FileReader()

    reader.onload = () => {
      const image = new Image()
      image.onload = () => resolve(image)
      image.onerror = () => reject(new Error('图片加载失败'))
      image.src = String(reader.result || '')
    }

    reader.onerror = () => reject(new Error('图片读取失败'))
    reader.readAsDataURL(file)
  })
}

function includesAnyKeyword(label: string, keywords: string[]) {
  return keywords.some(keyword => label.includes(keyword))
}

async function runClassification(file: File) {
  isPredicting.value = true
  resetResult()

  if (previewUrl.value) {
    URL.revokeObjectURL(previewUrl.value)
  }
  previewUrl.value = URL.createObjectURL(file)

  try {
    await ensureModelLoaded()

    if (!model) {
      throw new Error('模型加载失败')
    }

    const image = await fileToImageElement(file)
    const predictions = await model.classify(image, 5)
    rawLabel.value = predictions[0]?.className ?? '未知'

    let bestCat = 0
    let bestDog = 0

    for (const item of predictions) {
      const label = item.className.toLowerCase()

      if (includesAnyKeyword(label, catKeywords)) {
        bestCat = Math.max(bestCat, item.probability)
      }

      if (includesAnyKeyword(label, dogKeywords)) {
        bestDog = Math.max(bestDog, item.probability)
      }
    }

    const topScore = Math.max(bestCat, bestDog)
    if (topScore === 0) {
      species.value = '未识别为猫或狗'
      confidence.value = (predictions[0]?.probability ?? 0) * 100
      isShowingResult.value = true
      return
    }

    species.value = bestCat >= bestDog ? '猫' : '狗'
    confidence.value = topScore * 100
    isShowingResult.value = true
  } catch (error) {
    errorMessage.value = error instanceof Error ? error.message : '识别失败，请重试'
  } finally {
    isPredicting.value = false
  }
}

watch(imageInput, async (value) => {
  const file = extractFile(value)

  if (!file) {
    resetResult()
    return
  }

  await runClassification(file)
})

onBeforeUnmount(() => {
  if (previewUrl.value) {
    URL.revokeObjectURL(previewUrl.value)
  }
})
</script>

<template>
  <UContainer class="my-10">
    <div class="w-full h-[60vh] flex items-center justify-center">
      <UFileUpload
        v-model="imageInput"
        label="拖拽到此处或点击以上传图片"
        size="xl"
        accept="image/*"
        class="w-full h-full"
      />
    </div>
    <div
      v-if="isLoadingModel || isPredicting"
      class="text-center my-8 text-gray-500 w-full flex gap-2 flex-col items-center justify-center"
    >
      <ISpinner size="lg" />
      <p v-if="isLoadingModel">
        正在加载识别模型...
      </p>
      <p v-else-if="isPredicting">
        正在识别中...
      </p>
    </div>
    <p
      v-if="errorMessage"
      class="text-center my-8 text-red-500"
    >
      {{ errorMessage }}
    </p>
    <div
      v-if="isShowingResult"
      class="text-center my-8"
    >
      <p class="text-4xl font-bold mb-2">
        {{ species }}
      </p>
      <p class="text-gray-500">
        置信度：{{ formatConfidence }}
      </p>
      <p class="text-gray-500">
        模型标签：{{ rawLabel }}
      </p>
    </div>
  </UContainer>
</template>

<style>
img {
  object-fit: contain;
}
</style>
