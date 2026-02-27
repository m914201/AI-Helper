<template>
  <component
    :is="as || 'button'"
    :class="mergedClass"
    v-bind="attrsWithoutClass"
  >
    <slot />
  </component>
</template>

<script setup>
import { computed, useAttrs } from 'vue'
import { cva } from 'class-variance-authority'
import { cn } from '@/lib/utils'

defineOptions({ inheritAttrs: false })

const props = defineProps({
  variant: { type: String, default: 'default' },
  size: { type: String, default: 'default' },
  as: { type: [String, Object], default: 'button' },
})

const attrs = useAttrs()

const buttonVariants = cva(
  'inline-flex items-center justify-center whitespace-nowrap rounded-lg text-sm font-semibold ring-offset-background transition-all focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        default: 'bg-blue-600 text-white hover:bg-blue-700 shadow-sm hover:shadow-md',
        outline: 'border border-slate-200 bg-white text-slate-900 hover:bg-slate-50 hover:text-blue-600',
        ghost: 'text-slate-600 hover:bg-slate-100 hover:text-slate-900',
        link: 'text-blue-600 underline-offset-4 hover:underline',
        white: 'bg-white text-blue-600 hover:bg-blue-50 shadow-sm',
        'outline-white': 'border border-white/40 text-white hover:bg-white/10',
      },
      size: {
        default: 'h-10 px-5 py-2',
        sm: 'h-8 px-3 text-xs',
        lg: 'h-12 px-8 text-base',
        xl: 'h-14 px-10 text-lg',
        icon: 'h-10 w-10',
      },
    },
    defaultVariants: { variant: 'default', size: 'default' },
  }
)

const mergedClass = computed(() => cn(buttonVariants({ variant: props.variant, size: props.size }), attrs.class))
const attrsWithoutClass = computed(() => {
  const { class: _, ...rest } = attrs
  return rest
})
</script>
