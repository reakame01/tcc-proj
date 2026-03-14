<template>
  <div class="pa-4">
    <div>
      <component :is="currentComponent" />
      <div v-if="!currentComponent" class="text-center">
        <h1>IC Case: IT no {{ formattedId }}</h1>
        <p>
          This is a placeholder page for <strong>IC Case</strong> number <strong>{{ formattedId }}</strong>.
        </p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const route = useRoute()
const id = Number(route.params.id)
const formattedId = id < 10 ? `0${id}` : String(id)

// Dynamic component imports
const components = {
  ITCase01: await import('~/components/ITCase01.vue').then(m => m.default),
  ITCase02: await import('~/components/ITCase02.vue').then(m => m.default),
  ITCase03: await import('~/components/ITCase03.vue').then(m => m.default),
  ITCase04: await import('~/components/ITCase04.vue').then(m => m.default),
  ITCase05: await import('~/components/ITCase05.vue').then(m => m.default),
  ITCase06: await import('~/components/ITCase06.vue').then(m => m.default),
  ITCase07: await import('~/components/ITCase07.vue').then(m => m.default),
  ITCase08: await import('~/components/ITCase08.vue').then(m => m.default),
  ITCase09: await import('~/components/ITCase09.vue').then(m => m.default),
  ITCase10: await import('~/components/ITCase10.vue').then(m => m.default)
} as const

const currentComponent = computed(() => {
  const componentName = `ITCase${formattedId}` as keyof typeof components
  return components[componentName] || null
})
</script>
