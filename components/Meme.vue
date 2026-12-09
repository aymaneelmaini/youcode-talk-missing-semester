<script setup lang="ts">
defineProps<{ src: string; top?: string; bottom?: string; caption?: string }>()
</script>

<template>
  <figure class="meme">
    <div class="meme-frame">
      <img :src="src" alt="" />
      <span v-if="top" class="meme-text meme-top">{{ top }}</span>
      <span v-if="bottom" class="meme-text meme-bottom">{{ bottom }}</span>
      <slot />
    </div>
    <figcaption v-if="caption">{{ caption }}</figcaption>
  </figure>
</template>

<style scoped>
.meme {
  margin: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}
.meme-frame {
  position: relative;
  border-radius: 14px;
  overflow: hidden;
  box-shadow: 8px 8px 0 var(--ink);
  border: 3px solid var(--ink);
}
.meme-frame img {
  display: block;
  max-height: 360px;
  max-width: 100%;
}
.meme-text {
  position: absolute;
  left: 4%;
  right: 4%;
  text-align: center;
  font-family: 'Anton', Impact, sans-serif;
  text-transform: uppercase;
  color: #fff;
  font-size: 1.9rem;
  line-height: 1.1;
  -webkit-text-stroke: 1.5px #000;
  text-shadow: 2px 2px 0 #000;
}
.meme-top { top: 3%; }
.meme-bottom { bottom: 3%; }
figcaption {
  font-size: 1.25rem;
  max-width: 44rem;
  text-align: center;
}
</style>
