<template>
  <main class="portfolio" aria-label="Portfolio Mutia Zahra">
    <Frame
      v-for="(image, index) in portfolioImages"
      :key="image"
      :src="image"
      :alt="`Portfolio Mutia Zahra — bagian ${index + 1}`"
    />
  </main>
</template>

<script setup>
import Frame from './components/Frame.vue'

const portfolioImages = Object.entries(
  import.meta.glob('./assets/*.png', {
    eager: true,
    import: 'default',
    query: '?url',
  }),
)
  .sort(([first], [second]) =>
    Number(first.match(/(\d+)\.png$/)[1]) - Number(second.match(/(\d+)\.png$/)[1]),
  )
  .map(([, image]) => image)
</script>
