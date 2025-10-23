<template>
  <div class="computed-watch-demo">
    <h3>Computed Properties and Watchers Demo</h3>
    <input v-model.number="num" placeholder="Enter a number" />
    <p>Double (computed): {{ doubleNum }}</p>
    <p>Watcher Result: {{ watcherMessage }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      num: 0,
      watcherMessage: ''
    };
  },
  computed: {
    doubleNum() {
      return this.num * 2;
    }
  },
  watch: {
    num(newValue) {
      this.watcherMessage = `You entered: ${newValue}`;
    }
  }
};
</script>

<style scoped>
.computed-watch-demo {
  margin: 20px;
}
</style>