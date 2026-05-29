<template>
  <div class="crud-card">
    <img :src="`/images/${color}.png`" :alt="color" @error="handleImgError" ref="imgRef" />
    <div class="crud-info">
      <h3>Name: {{ properCase(name) }}</h3>
      <div class="crud-actions">
        <select :value="color" @change="update">
          <option value="green">Green</option>
          <option value="red">Red</option>
        </select>
        <button @click="del">Delete</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  props: ['id', 'color', 'name'],
  emits: ['update', 'delete'],
  methods: {
    update(val) {
      this.$emit('update', this.id, val.target.selectedOptions[0].value);
    },
    del() {
      this.$emit('delete', this.id);
    },
    handleImgError() {
      // fallback: draw colored circle as SVG data URL
      const c = this.color === 'green' ? '#27ae60' : '#e74c3c';
      this.$refs.imgRef.src = `data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' width='80' height='80'><circle cx='40' cy='40' r='36' fill='${encodeURIComponent(c)}'/><text x='40' y='48' font-size='28' text-anchor='middle' fill='white'>👾</text></svg>`;
    }
  },
  filters: {
    properCase(string) {
      return string.charAt(0).toUpperCase() + string.slice(1);
    }
  },
  computed: {
    properCase() {
      return (string) => string.charAt(0).toUpperCase() + string.slice(1);
    }
  }
}
</script>
