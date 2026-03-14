<template>
  <div class="pa-4">
    <h1>IC Case: IT no {{ formattedId }}</h1>
    <p>
      This is a placeholder page for <strong>IC Case</strong> number <strong>{{ formattedId }}</strong>.
    </p>
  </div>
</template>

<script setup lang="ts">
const route = useRoute()
const id = Number(route.params.id)
const formattedId = id < 10 ? `0${id}` : String(id)
</script>
