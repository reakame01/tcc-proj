<template>
  <v-app>
    <v-app-bar app elevated>
      <v-toolbar-title class="text-h6">TCC Application</v-toolbar-title>

      <v-spacer />

      <v-btn text to="/">Home</v-btn>

      <v-menu open-on-hover offset-y>
        <template #activator="{ props }">
          <v-btn text v-bind="props">
            IT Case
            <v-icon class="ml-1">mdi-menu-down</v-icon>
          </v-btn>
        </template>

        <v-list>
          <v-list-item
            v-for="n in 10"
            :key="n"
            :to="`/it-case/${n}`"
            link
          >
            <v-list-item-title>IT no {{ n < 10 ? `0${n}` : n }}</v-list-item-title>
          </v-list-item>
        </v-list>
      </v-menu>

      <v-btn text to="/about">About Me</v-btn>
    </v-app-bar>

    <v-main>
      <NuxtPage />
    </v-main>
  </v-app>
</template>
