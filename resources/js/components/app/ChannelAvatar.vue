<script setup lang="ts">
import type { HTMLAttributes } from 'vue';
import { computed, ref, watch } from 'vue';

import VerifiedBadge from '@/components/app/VerifiedBadge.vue';
import PlatformLogo from '@/components/PlatformLogo.vue';
import { Avatar } from '@/components/ui/avatar';
import {
    Tooltip,
    TooltipContent,
    TooltipProvider,
    TooltipTrigger,
} from '@/components/ui/tooltip';
import {
    getPlatformLabel,
    getPlatformLogo,
} from '@/composables/usePlatformLogo';
import { cn } from '@/lib/utils';
import type { VerifiedBadge as VerifiedBadgeType } from '@/types/app/social-account';
import { isConnectionLost, type SocialAccountStatusValue } from '@/types/social-account-status';

type ChannelAvatarSize = 20 | 24 | 28 | 32 | 40 | 44 | 64;

type ChannelAvatarRing = 'background' | 'card' | 'popover' | 'sidebar';

interface SizeSpec {
    avatar: string;
    fallback: string;
    badge: number;
    offset: string;
    reserve: string;
    dot: string;
    verified: string;
}

/**
 * The badge sits outside the avatar's bottom-end corner: it overhangs by about
 * a third of its size on the end side and a fifth at the bottom, and `reserve`
 * keeps that overhang clear of whatever follows the avatar.
 */
const SIZES: Record<ChannelAvatarSize, SizeSpec> = {
    20: {
        avatar: 'size-5 rounded-md',
        fallback: 'text-[8px]',
        badge: 10,
        offset: '-end-1 -bottom-0.5',
        reserve: 'me-0.5',
        dot: '-top-0.5 -start-0.5 size-1.5',
        verified: '-top-1 -end-1 size-2.5',
    },
    24: {
        avatar: 'size-6 rounded-md',
        fallback: 'text-[9px]',
        badge: 12,
        offset: '-end-1 -bottom-0.5',
        reserve: 'me-0.5',
        dot: '-top-0.5 -start-0.5 size-2',
        verified: '-top-1 -end-1 size-3',
    },
    28: {
        avatar: 'size-7 rounded-md',
        fallback: 'text-[10px]',
        badge: 18,
        offset: '-end-1.5 -bottom-1',
        reserve: 'me-1',
        dot: '-top-0.5 -start-0.5 size-2',
        verified: '-top-1 -end-1 size-3.5',
    },
    32: {
        avatar: 'size-8 rounded-lg',
        fallback: 'text-[10px]',
        badge: 18,
        offset: '-end-1.5 -bottom-1',
        reserve: 'me-1',
        dot: '-top-0.5 -start-0.5 size-2.5',
        verified: '-top-1 -end-1 size-4',
    },
    40: {
        avatar: 'size-10 rounded-xl',
        fallback: 'text-xs',
        badge: 22,
        offset: '-end-2 -bottom-1',
        reserve: 'me-1.5',
        dot: '-top-1 -start-1 size-2.5',
        verified: '-top-1 -end-1 size-4.5',
    },
    44: {
        avatar: 'size-11 rounded-xl',
        fallback: 'text-xs',
        badge: 24,
        offset: '-end-2 -bottom-1',
        reserve: 'me-1.5',
        dot: '-top-1 -start-1 size-3',
        verified: '-top-1 -end-1 size-5',
    },
    64: {
        avatar: 'size-16 rounded-2xl',
        fallback: 'text-sm',
        badge: 28,
        offset: '-end-2.5 -bottom-1.5',
        reserve: 'me-2',
        dot: '-top-1 -start-1 size-3.5',
        verified: '-top-1.5 -end-1.5 size-6',
    },
};

const props = withDefaults(
    defineProps<{
        platform: string;
        name: string;
        src?: string | null;
        size?: ChannelAvatarSize;
        ring?: ChannelAvatarRing;
        status?: SocialAccountStatusValue | null;
        accountId?: string | null;
        reserveSpace?: boolean;
        badge?: boolean;
        avatarClass?: HTMLAttributes['class'];
        verified?: VerifiedBadgeType | null;
        /** `square` keeps the system's rounded square; `round` makes a circle. */
        shape?: 'square' | 'round';
    }>(),
    {
        src: null,
        size: 32,
        ring: 'background',
        status: null,
        accountId: null,
        reserveSpace: true,
        badge: true,
        avatarClass: undefined,
        verified: null,
        shape: 'square',
    },
);

const spec = computed(() => SIZES[props.size]);

const ringClasses: Record<ChannelAvatarRing, string> = {
    background: 'ring-background',
    card: 'ring-card',
    popover: 'ring-popover',
    sidebar: 'ring-sidebar',
};

const disconnected = computed(() => isConnectionLost(props.status));

const imageFailed = ref(false);

watch(
    () => props.src,
    () => {
        imageFailed.value = false;
    },
);

const handleImageError = (): void => {
    imageFailed.value = true;
};

const showAvatarImage = computed((): boolean => {
    if (!props.src) {
        return false;
    }

    return !imageFailed.value;
});

const showCornerBadge = computed((): boolean => {
    if (!props.badge) {
        return false;
    }

    return showAvatarImage.value;
});

const wrapperClass = computed((): string => {
    if (props.reserveSpace && props.badge) {
        return cn('relative inline-flex shrink-0', spec.value.reserve);
    }

    return 'relative inline-flex shrink-0';
});

const shapeClass = computed((): string => {
    if (props.shape === 'round') {
        return 'rounded-full';
    }

    return '';
});

const avatarTileClass = computed((): string =>
    cn(spec.value.avatar, shapeClass.value, props.avatarClass),
);

const logoTileClass = computed((): string =>
    cn(
        'inline-flex shrink-0 overflow-hidden',
        spec.value.avatar,
        shapeClass.value,
        props.avatarClass,
    ),
);

const platformLogo = computed((): string => getPlatformLogo(props.platform));
const platformLabel = computed((): string => getPlatformLabel(props.platform));

const verifiedTestId = computed((): string => {
    if (props.accountId) {
        return `channel-avatar-verified-${props.accountId}`;
    }

    return 'channel-avatar-verified';
});

const disconnectedTestId = computed((): string => {
    if (props.accountId) {
        return `channel-avatar-disconnected-${props.accountId}`;
    }

    return 'channel-avatar-disconnected';
});
</script>

<template>
    <span :class="wrapperClass">
        <Avatar
            v-if="showAvatarImage"
            :src="src"
            :name="name"
            :class="avatarTileClass"
            :fallback-class="['bg-secondary font-bold', spec.fallback]"
            @error="handleImageError"
        />
        <span
            v-else
            :class="logoTileClass"
            data-testid="channel-avatar-platform-fallback"
        >
            <img
                :src="platformLogo"
                :alt="platformLabel"
                class="aspect-square size-full object-cover"
            />
        </span>
        <PlatformLogo
            v-if="showCornerBadge"
            :platform="platform"
            :size="spec.badge"
            :ring="ring"
            :title="null"
            :class="['absolute', spec.offset]"
        />
        <VerifiedBadge
            v-if="verified"
            :badge="verified"
            :class="['absolute z-10 rounded-full bg-white', spec.verified]"
            :data-testid="verifiedTestId"
        />
        <TooltipProvider v-if="disconnected" :delay-duration="200">
            <Tooltip>
                <TooltipTrigger as-child>
                    <span
                        role="img"
                        :aria-label="$t('channels.connection_lost_hint')"
                        :class="[
                            'absolute z-10 rounded-full bg-destructive ring-2',
                            spec.dot,
                            ringClasses[ring],
                        ]"
                        :data-testid="disconnectedTestId"
                    />
                </TooltipTrigger>
                <TooltipContent>
                    {{ $t('channels.connection_lost_hint') }}
                </TooltipContent>
            </Tooltip>
        </TooltipProvider>
        <slot />
    </span>
</template>
