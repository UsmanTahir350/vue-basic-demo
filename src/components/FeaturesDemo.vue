<template>
  <div>
    <h2>Vue.js Features Demo</h2>

    <div>
      <h3>Vue Instance</h3>
      <p>Title: {{ title }}</p>
      <input v-model="title" placeholder="Change the title" />
    </div>

    <div>
      <h3>Vue Directives</h3>
      <button @click="toggleShow">Toggle Message</button>
      <p v-if="isVisible">This message is conditionally rendered using v-if.</p>
      <p v-show="isVisible">This message is shown or hidden using v-show.</p>
    </div>

    <div>
      <h3>List Rendering with v-for</h3>
      <ul>
        <li v-for="item in items" :key="item">{{ item }}</li>
      </ul>
    </div>

    <div>
      <h3>Computed Properties</h3>
      <p>Original Number: <input v-model.number="number" placeholder="Enter a number" /></p>
      <p>Computed Double: {{ doubleNumber }}</p>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      title: 'Welcome to Vue.js',
      isVisible: true,
      items: ['Apple', 'Banana', 'Cherry'],
      number: 0,
    };
  },
  computed: {
    doubleNumber() {
      return this.number * 2;
    },
  },
  methods: {
    toggleShow() {
      this.isVisible = !this.isVisible;
    },
  },
};
</script>

<style scoped>
h2 {
  color: #42b983;
}
</style>