<template>
  <div class="directives-demo">
    <h2>Vue Directives Demo</h2>

    <div class="box">
      <h3>Toggle Visibility with v-if</h3>
      <button @click="toggleIf">Toggle v-if</button>
      <p v-if="isIfVisible">This text is conditionally rendered with v-if.</p>
    </div>

    <div class="box">
      <h3>Toggle Visibility with v-show</h3>
      <button @click="toggleShow">Toggle v-show</button>
      <p v-show="isShowVisible">This text is shown/hidden with v-show.</p>
    </div>

    <div class="box">
      <h3>List Rendering with v-for</h3>
      <ul>
        <li v-for="item in items" :key="item">{{ item }}</li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      isIfVisible: true,
      isShowVisible: true,
      items: ['Apple', 'Banana', 'Cherry', 'Date']
    };
  },
  methods: {
    toggleIf() {
      this.isIfVisible = !this.isIfVisible;
    },
    toggleShow() {
      this.isShowVisible = !this.isShowVisible;
    }
  }
};
</script>

<style scoped>
.box {
  margin: 20px 0;
  padding: 10px;
  border: 1px solid #ccc;
}
</style>