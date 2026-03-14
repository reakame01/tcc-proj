<script setup>
useHead({
  meta: [
    { name: 'viewport', content: 'width=device-width, initial-scale=1' }
  ],
  link: [
    { rel: 'icon', href: '/favicon.ico' }
  ],
  htmlAttrs: {
    lang: 'en'
  }
})

const title = 'TCC Application'
const description = 'A simple Nuxt + Vuetify starter with a navbar and dropdown menu.'

useSeoMeta({
  title,
  description,
  ogTitle: title,
  ogDescription: description,
  twitterCard: 'summary_large_image'
})
</script>

<template>
  <v-app>
    <v-app-bar 
      app 
      elevation="4"
      color="primary"
      dark
      height="65"
    >
      <v-toolbar-title class="text-h5 font-weight-bold white--text">
        TCC Application
      </v-toolbar-title>

      <v-spacer />

      <v-btn 
        to="/" 
        text 
        class="white--text"
        variant="text"
      >
        <v-icon left>mdi-home</v-icon>
        Home
      </v-btn>

      <v-menu open-on-hover offset-y>
        <template #activator="{ props }">
          <v-btn 
            text 
            v-bind="props"
            class="white--text"
            variant="text"
          >
            IT Case
            <v-icon class="ml-1">mdi-menu-down</v-icon>
          </v-btn>
        </template>

        <v-list density="compact" elevation="8">
          <v-list-item
            v-for="n in 10"
            :key="n"
            :to="`/ic-case/${n}`"
            link
            class="hover:bg-blue-50"
          >
           
              
  
            <v-list-item-title class="font-weight-medium"><v-icon color="primary">mdi-folder</v-icon> IT no {{ n < 10 ? `0${n}` : n }}</v-list-item-title>
          </v-list-item>
        </v-list>
      </v-menu>

      <v-btn 
        to="/about" 
        text 
        class="white--text"
        variant="text"
      >
        <v-icon left>mdi-account</v-icon>
        About Me
      </v-btn>
    </v-app-bar>

    <v-main>
      <NuxtPage />
    </v-main>
  </v-app>
</template>

