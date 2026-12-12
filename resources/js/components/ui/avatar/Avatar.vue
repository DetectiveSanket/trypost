<script setup lang="ts">
import type { HTMLAttributes } from "vue"
import { computed, onMounted, ref, watch } from "vue"
import { AvatarRoot } from "reka-ui"
import { cn } from "@/lib/utils"
import { getInitials } from "@/composables/app/useInitials"

const props = defineProps<{
  class?: HTMLAttributes["class"]
  src?: string | null
  name?: string
  fallbackClass?: HTMLAttributes["class"]
}>()

const emit = defineEmits<{
  error: []
}>()

const imageRef = ref<HTMLImageElement | null>(null)
const imageFailed = ref(false)

watch(
  () => props.src,
  () => {
    imageFailed.value = false
  },
)

const handleImageError = (): void => {
  if (imageFailed.value) {
    return
  }

  imageFailed.value = true
  emit("error")
}

onMounted(() => {
  if (imageRef.value && imageRef.value.complete && imageRef.value.naturalWidth === 0) {
    handleImageError()
  }
})

const hasProps = computed((): boolean => {
  if (props.src !== undefined) {
    return true
  }

  return props.name !== undefined
})

const showImage = computed((): boolean => {
  if (!props.src) {
    return false
  }

  return !imageFailed.value
})

const imageSrc = computed((): string => {
  if (!props.src) {
    return ""
  }

  return props.src
})

const initials = computed((): string => {
  if (!props.name) {
    return ""
  }

  return getInitials(props.name)
})
</script>

<template>
  <AvatarRoot
    data-slot="avatar"
    :class="cn('relative flex size-8 shrink-0 overflow-hidden rounded-full', props.class)"
  >
    <template v-if="hasProps">
      <img
        v-if="showImage"
        ref="imageRef"
        :src="imageSrc"
        :alt="name"
        class="aspect-square size-full object-cover"
        @error="handleImageError"
      />
      <div
        v-else
        :class="cn('flex size-full items-center justify-center bg-muted font-medium', props.fallbackClass)"
      >
        {{ initials }}
      </div>
    </template>
    <slot v-else />
  </AvatarRoot>
</template>
