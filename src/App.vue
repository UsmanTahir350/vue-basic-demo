<attachment id="file:src/App.vue">
<template>
  <div id="app">
    <Header />
    <FeaturesDemo />
    <DirectivesDemo />
    <LifecycleDemo />
    <ComputedWatchDemo />
  </div>
</template>

<script>
import Header from './components/Header.vue';
import FeaturesDemo from './components/FeaturesDemo.vue';
import DirectivesDemo from './components/DirectivesDemo.vue';
import LifecycleDemo from './components/LifecycleDemo.vue';
import ComputedWatchDemo from './components/ComputedWatchDemo.vue';

export default {
  components: {
    Header,
    FeaturesDemo,
    DirectivesDemo,
    LifecycleDemo,
    ComputedWatchDemo
  }
}
</script>

<style>
/* Add any global styles here */
</style>
</attachment>