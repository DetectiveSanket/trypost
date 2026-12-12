<script setup lang="ts">
import { computed, onMounted, ref, watch } from 'vue';

import type { PreviewAccount } from '@/components/app/posts/previews/types';
import {
    getPlatformLabel,
    getPlatformLogo,
} from '@/composables/usePlatformLogo';

const props = withDefaults(
    defineProps<{
        account: PreviewAccount;
        square?: boolean;
    }>(),
    { square: false },
);

const imageRef = ref<HTMLImageElement | null>(null);
const imageFailed = ref(false);

watch(
    () => props.account.avatar_url,
    () => {
        imageFailed.value = false;
    },
);

const handleImageError = (): void => {
    imageFailed.value = true;
};

onMounted(() => {
    if (
        imageRef.value &&
        imageRef.value.complete &&
        imageRef.value.naturalWidth === 0
    ) {
        imageFailed.value = true;
    }
});

const showAvatarImage = computed((): boolean => {
    if (!props.account.avatar_url) {
        return false;
    }

    return !imageFailed.value;
});

const avatarSrc = computed((): string => {
    if (!props.account.avatar_url) {
        return '';
    }

    return props.account.avatar_url;
});

const shapeClass = computed((): string => {
    if (props.square) {
        return 'rounded-md';
    }

    return 'rounded-full';
});

const platformLogo = computed((): string =>
    getPlatformLogo(props.account.platform),
);
const platformLabel = computed((): string =>
    getPlatformLabel(props.account.platform),
);
</script>

<template>
    <span
        class="flex shrink-0 items-center justify-center overflow-hidden bg-primary-strong text-sm font-medium text-primary-strong-foreground"
        :class="shapeClass"
    >
        <img
            v-if="showAvatarImage"
            ref="imageRef"
            :src="avatarSrc"
            :alt="account.display_label"
            class="size-full object-cover"
            @error="handleImageError"
        />
        <img
            v-else
            :src="platformLogo"
            :alt="platformLabel"
            class="size-full object-cover"
        />
    </span>
</template>
