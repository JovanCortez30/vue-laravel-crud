<template>
  <div>
    <div class="heading">
      <h1>Cruds</h1>
    </div>
    <div id="app-container">
      <button class="add-btn" @click="create">Add</button>

      <p v-if="loading" class="loading">Loading cruds...</p>

      <crud-component
        v-for="crud in cruds"
        v-bind="crud"
        :key="crud.id"
        @update="update"
        @delete="del"
      ></crud-component>
    </div>
  </div>
</template>

<script>
function Crud({ id, color, name }) {
  this.id = id;
  this.color = color;
  this.name = name;
}

import CrudComponent from './components/CrudComponent.vue';
import axios from 'axios';

export default {
  components: { CrudComponent },
  data() {
    return {
      cruds: [],
      loading: false
    }
  },
  methods: {
    async create() {
      try {
        const names = ['Zxqvbnm','Fjvxyhsh','Krtplmn','Wqzbxvc','Mnbvcxz','Plokijuh'];
        const colors = ['red', 'green'];
        const newCrud = {
          name: names[Math.floor(Math.random() * names.length)],
          color: colors[Math.floor(Math.random() * colors.length)]
        };
        const { data } = await axios.post('/api/cruds', newCrud);
        this.cruds.push(new Crud(data));
      } catch (e) {
        console.error('Error creating:', e);
      }
    },
    async read() {
      this.loading = true;
      try {
        const { data } = await axios.get('/api/cruds');
        this.cruds = data.map(c => new Crud(c));
      } catch (e) {
        console.error('Error reading:', e);
      } finally {
        this.loading = false;
      }
    },
    async update(id, color) {
      try {
        await axios.put(`/api/cruds/${id}`, { color });
        const crud = this.cruds.find(c => c.id === id);
        if (crud) crud.color = color;
      } catch (e) {
        console.error('Error updating:', e);
      }
    },
    async del(id) {
      try {
        await axios.delete(`/api/cruds/${id}`);
        this.cruds = this.cruds.filter(c => c.id !== id);
      } catch (e) {
        console.error('Error deleting:', e);
      }
    }
  },
  created() {
    this.read();
  }
}
</script>
