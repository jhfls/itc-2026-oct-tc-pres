<script setup lang="ts">
import { encodeQR } from 'qr';
import { computed } from 'vue';

const { content } = defineProps<{
  content: string
}>();

const display = computed(() => encodeQR(content, 'svg'));
</script>

<template>
  <div v-html="display"></div>
</template>
