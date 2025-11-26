<template>
  <div class="player">
    <h3>{{ label }}</h3>

    <div :id="waveId" class="waveform"></div>

    <button @click="togglePlay">{{ isPlaying ? 'Pause' : 'Play' }}</button>
  </div>
</template>

<script setup>
import { onMounted, ref, onBeforeUnmount } from "vue";
import WaveSurfer from "wavesurfer.js";

const props = defineProps({
  id: String,
  src: String,
  label: String,
});

const waveId = `wave-${props.id}`;
let wavesurfer = null;
const isPlaying = ref(false);

onMounted(() => {
  wavesurfer = WaveSurfer.create({
    container: `#${waveId}`,
    waveColor: "#aaa",
    progressColor: "#007bff",
    height: 90,
    responsive: true,
  });

  wavesurfer.load(props.src);

  wavesurfer.on("play", () => (isPlaying.value = true));
  wavesurfer.on("pause", () => (isPlaying.value = false));
  wavesurfer.on("finish", () => (isPlaying.value = false));
});

function togglePlay() {
  wavesurfer.playPause();
}

onBeforeUnmount(() => {
  wavesurfer.destroy();
});
</script>

<style>
.waveform {
  margin-bottom: 10px;
}
button {
  padding: 8px 15px;
  background: #007bff;
  border: none;
  color: white;
  border-radius: 6px;
  cursor: pointer;
}
</style>
