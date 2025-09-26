<template>
  <div class="container">
    <h1>Vue Image Gallery</h1>

    <!-- Search & Filter -->
    <div class="controls">
      <input
        v-model="searchQuery"
        type="text"
        placeholder="Search images..."
      />
      <select v-model="selectedCategory">
        <option value="">All</option>
        <option v-for="cat in categories" :key="cat" :value="cat">{{ cat }}</option>
      </select>
    </div>

    <!-- Gallery Component -->
    <Gallery :images="filteredImages" @image-click="openModal" />

    <!-- Modal -->
    <div v-if="selectedImage" class="modal" @click="closeModal">
      <img :src="selectedImage.url" :alt="selectedImage.title" />
    </div>
  </div>
</template>

<script>
import Gallery from "./components/Gallery.vue";

export default {
  components: { Gallery },
  data() {
    return {
      searchQuery: "",
      selectedCategory: "",
      selectedImage: null,
      images: [
        { id: 1, title: "Mountain", category: "Nature", url: "https://picsum.photos/id/1018/400/300" },
        { id: 2, title: "City Night", category: "City", url: "https://picsum.photos/id/1015/400/300" },
        { id: 3, title: "Beach", category: "Nature", url: "https://picsum.photos/id/1011/400/300" },
        { id: 4, title: "Architecture", category: "City", url: "https://picsum.photos/id/1005/400/300" },
        { id: 5, title: "Flowers", category: "Nature", url: "https://picsum.photos/id/1021/400/300" },
      ],
    };
  },
  computed: {
    categories() {
      return [...new Set(this.images.map(img => img.category))];
    },
    filteredImages() {
      return this.images.filter(img => {
        const matchesSearch = img.title.toLowerCase().includes(this.searchQuery.toLowerCase());
        const matchesCategory = this.selectedCategory ? img.category === this.selectedCategory : true;
        return matchesSearch && matchesCategory;
      });
    },
  },
  methods: {
    openModal(image) {
      this.selectedImage = image;
    },
    closeModal() {
      this.selectedImage = null;
    },
  },
};
</script>

<style>
body {
  font-family: system-ui, sans-serif;
  margin: 0;
  background-color: #f8f8f8;
}

.container {
  max-width: 900px;
  margin: auto;
  padding: 20px;
  text-align: center;
}

h1 {
  font-size: 2rem;
  margin-bottom: 20px;
}

.controls {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 20px;
}

.controls input,
.controls select {
  padding: 8px;
  font-size: 1rem;
  border: 1px solid #ccc;
  border-radius: 6px;
}

/* Modal */
.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.7);
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal img {
  max-width: 80%;
  max-height: 80%;
  border-radius: 10px;
  box-shadow: 0px 0px 20px rgba(255, 255, 255, 0.6);
}
</style>
