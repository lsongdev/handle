<script setup lang="ts">
import { t } from '~/i18n'

const homeUrl = import.meta.env.BASE_URL
</script>

<template>
  <div>
    <p text-center p-4>
      {{ t('no-future-play') }}
    </p>
    <a btn :href="homeUrl">{{ t('back-today') }}</a>
  </div>
</template>
