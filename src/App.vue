<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <div id="app">
    <nav>
      <router-link to="/">Login</router-link>
      <router-link to="/produtos">Produtos</router-link>
      <router-link to="/cadastro">Cadastro</router-link>
    </nav>
    <!--Onde as views sao mostrada quando chamadas na URL -->
    <router-view></router-view>
  </div>
</template>

<style scoped>
nav{
  padding: 10px;
  border-color: #f0f0f0;
  font-family: sans-serif;
}
a{
  text-decoration: none;
  margin-right: 10px;
  color: #333;
  font-weight: bold;
}
</style>
