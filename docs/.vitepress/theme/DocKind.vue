<script setup lang="ts">
import { useData } from 'vitepress';
const { frontmatter } = useData();
</script>

<!-- The product page is outside the docs: target="_self" makes the browser load it,
     instead of the docs router looking for it among the docs pages (a 404). -->
<template>
  <p v-if="frontmatter.kind" class="doc-kind">
    <a :href="frontmatter.productPage" target="_self">{{ frontmatter.product }}</a>
    <span :class="['doc-kind__tag', `doc-kind__tag--${frontmatter.kind}`]">{{ frontmatter.kindLabel }}</span>
  </p>
</template>
