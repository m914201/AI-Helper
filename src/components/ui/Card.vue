<template>
  <div :class="mergedClass" v-bind="attrsWithoutClass">
    <slot />
  </div>
</template>

<script setup>
import { computed, useAttrs } from 'vue'
import { cn } from '@/lib/utils'

defineOptions({ inheritAttrs: false })

const attrs = useAttrs()

const mergedClass = computed(() => cn('rounded-xl border border-slate-200 bg-white shadow-sm', attrs.class))
const attrsWithoutClass = computed(() => {
  const { class: _, ...rest } = attrs
  return rest
})
</script>
