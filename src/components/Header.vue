<attachment id="file:src/components/Header.vue">
<template>
  <header>
    <h1>Vue Basic Demo</h1>
    <nav>
      <ul>
        <li><a href="#features">Features</a></li>
        <li><a href="#directives">Directives</a></li>
        <li><a href="#lifecycle">Lifecycle Hooks</a></li>
        <li><a href="#computed">Computed Properties</a></li>
      </ul>
    </nav>
  </header>
</template>

<script>
export default {
  name: 'Header'
}
</script>

<style scoped>
header {
  background-color: #42b983;
  color: white;
  padding: 1rem;
  text-align: center;
}

nav ul {
  list-style-type: none;
  padding: 0;
}

nav ul li {
  display: inline;
  margin: 0 15px;
}

nav ul li a {
  color: white;
  text-decoration: none;
}
</style>
</attachment>