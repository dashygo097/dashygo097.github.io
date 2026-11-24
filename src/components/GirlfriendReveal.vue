<script setup lang="ts">
import { useTemplateRef } from "vue";
// Original Vine Boom by Bluezone Corporation, embedded for in-page playback.
// https://www.bluezone-corporation.com/blog/original-vine-boom-sound-effect
import boomSound from "../assets/vine-boom.mp3?inline";

const dialog = useTemplateRef<HTMLDialogElement>("dialog");
const audio = useTemplateRef<HTMLAudioElement>("audio");

function openReveal() {
  const sound = audio.value;
  if (sound) {
    sound.currentTime = 0;
    // Keep the reveal usable when the browser blocks audio playback.
    void sound.play().catch(() => {});
  }
  dialog.value?.showModal();
}
</script>

<template>
  <div class="girlfriend">
    <h3>Girlfriend</h3>
    <p>
      i actually have a
      <button class="reveal-button" type="button" aria-haspopup="dialog" @click="openReveal">gf</button>
    </p>
    <audio ref="audio" :src="boomSound" preload="auto" />

    <dialog ref="dialog" aria-labelledby="girlfriend-question">
      <h2 id="girlfriend-question">are you sure you want to see?</h2>
      <form method="dialog" class="dialog-actions">
        <button class="reveal-button" type="submit" autofocus>Cancel</button>
        <a class="reveal-button continue" href="https://www.bilibili.com/video/BV1Px411w7FH/">Go ahead</a>
      </form>
    </dialog>
  </div>
</template>

<style scoped>
h3 {
  margin: 0 0 1rem;
  font-size: 1rem;
  font-weight: 500;
}
p {
  margin: 0;
  color: var(--text-secondary);
  font-size: 0.875rem;
}
.reveal-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 2rem;
  padding: 0.25rem 0.75rem;
  border: 1px solid var(--border);
  border-radius: 0.6rem;
  background: var(--surface);
  color: var(--accent);
  font: inherit;
  cursor: pointer;
}
.reveal-button:hover {
  background: #272c35;
}
dialog {
  width: min(24rem, calc(100% - 2rem));
  padding: 1.5rem;
  border: 1px solid var(--border);
  border-radius: 1rem;
  background: var(--surface);
  color: var(--text);
}
dialog::backdrop {
  background: #0a0c10b3;
}
dialog h2 {
  margin: 0;
  font-size: 1.125rem;
  font-weight: 600;
}
.dialog-actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 0.75rem;
  margin-top: 1.25rem;
  font-size: 0.875rem;
}
.dialog-actions .reveal-button {
  min-height: 2.75rem;
}
.continue {
  background: #30394a;
}
.continue:hover {
  background: #3d4960;
}
</style>
