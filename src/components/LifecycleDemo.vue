<template>
  <div class="lifecycle-demo">
    <h2>Vue Lifecycle Hooks Demo</h2>
    <p>Current count: {{ count }}</p>
    <button @click="incrementCount">Increment Count</button>
    <p v-if="isMounted">Component is mounted!</p>
    <p v-if="isCreated">Component was created!</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      count: 0,
      isMounted: false,
      isCreated: false,
    };
  },
  created() {
    this.isCreated = true;
    console.log('Component created!');
  },
  mounted() {
    this.isMounted = true;
    console.log('Component mounted!');
  },
  methods: {
    incrementCount() {
      this.count++;
    },
  },
};
</script>

<style scoped>
.lifecycle-demo {
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 5px;
  margin: 10px 0;
}
</style>