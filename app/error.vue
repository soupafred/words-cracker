<script setup lang="ts">
useSeoMeta({
  title: 'Page not found',
  description: 'We are sorry but this page could not be found.'
});

useHead({
  htmlAttrs: {
    lang: 'en'
  }
});
</script>

<template>
  <UApp>
    <UError
      redirect="/"
      :clear="{
        color: 'neutral',
        size: 'xl',
        class: 'rounded-full',
        label: 'Back to home'
      }"
      :error="{
        statusCode: 404,
        statusMessage: 'Page not found',
        message: 'You look lost! Why are you even here?'
      }"
    />
  </UApp>
</template>
