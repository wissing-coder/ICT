<script setup>
import { computed, onBeforeUnmount, ref } from 'vue';

const props = defineProps({ acts: { type: Array, required: true } });
defineEmits(['clue']);
const current = ref(0);
const remaining = ref(20);
const playing = ref(false);
const skipped = ref(false);
const act = computed(() => props.acts[current.value]);
let timer;
function pause() {
  clearInterval(timer);
  playing.value = false;
}
function next(index) {
  current.value = index;
  remaining.value = 20;
}
function play() {
  if (playing.value) return pause();
  if (!remaining.value) next(0);
  playing.value = true;
  timer = setInterval(() => {
    if (--remaining.value > 0) return;
    if (current.value < props.acts.length - 1) next(current.value + 1);
    else pause();
  }, 1000);
}
function skip() {
  pause();
  skipped.value = true;
}
onBeforeUnmount(pause);
</script>

<template>
  <section v-if="!skipped" class="reconstruction panel" aria-label="现场重构">
    <img :src="'/assets/scenes/'+act.scene+'.webp'" alt="" loading="lazy">
    <div class="reconstruction-copy">
      <h3>{{ act.title }}</h3>
      <p aria-live="polite">{{ act.text }}</p>
      <div class="place-actions"><button v-for="id in act.ids" :key="id" @click="$emit('clue',id)">查看 {{ id }}</button></div>
      <div class="place-actions">
        <button @click="play">{{ playing ? '暂停重构' : '播放重构' }}</button>
        <button v-for="(beat,index) in acts" :key="beat.title" :aria-pressed="index===current" @click="next(index)">{{ beat.title }}</button>
        <button @click="skip">跳过演出</button>
      </div>
    </div>
  </section>
</template>
