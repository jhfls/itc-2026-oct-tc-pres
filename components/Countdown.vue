<script setup lang="ts">
import { useTimestamp } from '@vueuse/core';
import { computed } from 'vue';

const props = defineProps<{
  target: number
  warn: number
}>();

const timestamp = useTimestamp();
const isWarn = computed(() => timestamp.value >= props.warn);
const isEnded = computed(() => timestamp.value >= props.target);
const display = computed(() => {
  let milliseconds = Math.max(0, props.target - timestamp.value);
  let seconds = Math.floor(milliseconds / 1000);
  milliseconds -= seconds * 1000;
  let minutes = Math.floor(seconds / 60);
  seconds -= minutes * 60;
  let hours = Math.floor(minutes / 60);
  minutes -= hours * 60;
  return `${hours.toString().padStart(2, '0')}:${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}.${milliseconds.toString().padStart(3, '0')}`;
});
</script>

<template>
  <span :class="isWarn ? 'text-yellow-500' : isEnded ? 'text-red-500' : ''" v-text="display"></span>
</template>
