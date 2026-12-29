<template>
  <q-page class="flex flex-center bg-blue-grey-1 font-reg">
    <div class="fullscreen-container">
      <video ref="bgVideo" :src="videoSrc" autoplay loop  playsinline preload="auto" webkit-playsinline
        @canplaythrough="onReady" @error="reloadVideo" class="fullscreen-video">
      </video>
    </div>

  </q-page>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import { useProductSearch } from 'src/composables/useProductSearch.js';

const bgVideo = ref(null);
const videoSrc = ref('https://grupovizcarra.net/vmedia/aweepop.mp4');
let watchdogInterval = null;

const onReady = () => {
  bgVideo.value?.play().catch(() => {});
};

const reloadVideo = () => {
  const v = bgVideo.value;
  if (!v) return;
  const src = videoSrc.value;
  v.src = '';
  setTimeout(() => {
    v.src = src;
    v.load();
    v.play().catch(() => {});
  }, 500);
};

onMounted(() => {
  watchdogInterval = setInterval(() => {
    const v = bgVideo.value;
    if (!v) return;
    if (v.paused || v.readyState < 3) {
      v.play().catch(() => reloadVideo());
    }
  }, 10000);
});

onUnmounted(() => {
  if (watchdogInterval) clearInterval(watchdogInterval);
});
</script>

<style scoped>
.hidded {
  bottom: -50%;
}

.fullscreen-container {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
  background: black;
}

.fullscreen-video {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  min-width: 100vw;
  min-height: 100vh;
  width: auto;
  height: auto;
  object-fit: cover;
}

.blur-video {
  filter: blur(8px);
  transition: filter 0.5s ease-in-out;
}
</style>
