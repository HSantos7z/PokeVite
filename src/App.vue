<script setup>
</script>

<template>
  <!-- NAVBAR -->

  <div class="app-layout">
    <nav class="navbar navbar-expand-lg navbar-dark app-navbar">
      <div class="container-fluid">
        <router-link class="navbar-brand" to="/">
          <img src="@/assets/pokemon_pokeball.png" alt="Logo" width="30" height="30"
            class="d-inline-block align-text-top">
          PokeVite
        </router-link>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav"
          aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
          <ul class="navbar-nav">
            <li class="nav-item">
              <router-link class="nav-link" aria-current="page" to="/">Inicio</router-link>
            </li>
            <li class="nav-item">
              <router-link class="nav-link" to="/about">Sobre</router-link>
            </li>
          </ul>
        </div>
      </div>
    </nav>

    <!-- CONTENT -->
    <div class="main">
      <router-view></router-view>
    </div>

    <footer class="text-light app-footer">
      <div>Desenvolvido em 2026</div>
    </footer>
  </div>
</template>

<style>
.app-layout {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.app-navbar{
  background-color: var(--color-secondary);
  box-shadow: var(--shadow-sm);
  border-bottom: 3px solid var(--color-primary);
}

.app-navbar .nav-link.router-link-exact-active{
  color: #ffffff;
  font-weight: 600;
}

.main{
  flex: 1;
  padding-bottom: 2rem;
}

.app-footer {
  margin-top: auto;
  background-color: var(--color-secondary);
  color: rgba(255, 255, 255, 0.85);
  display: flex;
  align-items: center;
  justify-content: center;
  height: 56px;
  font-size: 0.9rem;
}

</style>