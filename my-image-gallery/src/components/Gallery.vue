<template>
  <div class="gallery">
    <div
      v-for="img in images"
      :key="img.id"
      class="gallery-item"
      @click="$emit('image-click', img)"
    >
      <img :src="img.url" :alt="img.title" />
      <div class="overlay">{{ img.title }}</div>
    </div>
  </div>
</template>

<script>
export default {
  props: ["images"],
};
</script>

<style scoped>
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 15px;
}

.gallery-item {
  position: relative;
  cursor: pointer;
  overflow: hidden;
  border-radius: 8px;
}

.gallery-item img {
  width: 100%;
  display: block;
  transition: transform 0.3s ease;
}

.gallery-item:hover img {
  transform: scale(1.05);
}

.overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  color: #fff;
  opacity: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
  transition: opacity 0.3s ease;
}

.gallery-item:hover .overlay {
  opacity: 1;
}
</style>
