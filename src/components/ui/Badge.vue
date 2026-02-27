<template>
  <div :class="mergedClass" v-bind="attrsWithoutClass">
    <slot />
  </div>
</template>

<script setup>
import { computed, useAttrs } from 'vue'
import { cva } from 'class-variance-authority'
import { cn } from '@/lib/utils'

defineOptions({ inheritAttrs: false })

const props = defineProps({
  variant: { type: String, default: 'default' },
})

const attrs = useAttrs()

const badgeVariants = cva(
  'inline-flex items-center rounded-full px-3 py-1 text-xs font-semibold transition-colors',
  {
    variants: {
      variant: {
        default: 'bg-blue-100 text-blue-700 border border-blue-200',
        secondary: 'bg-slate-100 text-slate-700 border border-slate-200',
        success: 'bg-emerald-100 text-emerald-700 border border-emerald-200',
        warning: 'bg-amber-100 text-amber-700 border border-amber-200',
        danger: 'bg-red-100 text-red-700 border border-red-200',
        outline: 'border border-current',
      },
    },
    defaultVariants: { variant: 'default' },
  }
)

const mergedClass = computed(() => cn(badgeVariants({ variant: props.variant }), attrs.class))
const attrsWithoutClass = computed(() => {
  const { class: _, ...rest } = attrs
  return rest
})
</script>
