<script setup lang="ts">
import { ref } from 'vue'

const title = ref('标题');

function onClick() {
  const newTitle = prompt('请输入项目标题', title.value);
  if (newTitle)
    title.value = newTitle;
}
</script>

<template>
  <h1>
    项目演示：
    <a class="cursor-text" @click="onClick">
      {{ title }}
    </a>
  </h1>
</template>
