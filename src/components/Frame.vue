<template>
  <div class="frame" ref="el">
    <img :src="src" :alt="alt" class="image" />
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'

const props = defineProps({
  src: { type: String, required: true },
  alt: { type: String, default: '' }
})

const el = ref(null)

onMounted(() => {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible')
        observer.unobserve(entry.target)
      }
    })
  }, { threshold: 0.1 })
  if (el.value) {
    observer.observe(el.value)
  }
})
</script>

<style scoped>
.frame {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.6s ease-out, transform 0.6s ease-out;
}
.frame.visible {
  opacity: 1;
  transform: none;
}
.image {
  width: 100%;
  display: block;
}
</style>
