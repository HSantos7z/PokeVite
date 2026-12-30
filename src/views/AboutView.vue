<script setup>
import vueIcon from '@/assets/vuejs.svg'
import routerIcon from '@/assets/routes.svg'
import viteIcon from '@/assets/flash.svg'
import bootstrapIcon from '@/assets/bootstrap.svg'
import pokeIcon from '@/assets/pokeball.svg'
import githubIcon from '@/assets/github.svg'
import linkedinIcon from '@/assets/linkedin.svg'

const techs = [
  {
    name: 'Vue 3',
    icon: vueIcon,
    color: '#42b883',
    url: 'https://vuejs.org/guide/introduction.html'
  },
  {
    name: 'Vue Router',
    icon: routerIcon,
    color: '#42b883',
    url: 'https://router.vuejs.org/'
  },
  {
    name: 'Vite',
    icon: viteIcon,
    color: '#646cff',
    url: 'https://vite.dev'
  },
  {
    name: 'Bootstrap 5',
    icon: bootstrapIcon,
    color: '#1867C0',
    url: 'https://getbootstrap.com/docs/5.3/getting-started/introduction/'
  },
  {
    name: 'PokeAPI',
    icon: pokeIcon,
    color: '#ff6347',
    url: 'https://pokeapi.co/'
  }
]
</script>

<template>
  <div class="container">
    <div class="card about-card mt-4">
      <h2 class="about-title text-center mt-4">
        Sobre o projeto
      </h2>
      <hr>
      <div class="card-body">
        <p class="text-center">Projeto desenvolvido junto ao curso da Udemy, com o objetivo de criar uma pokedex
          utilizando Vite, Vue e suas tecnologias e a API do PokeAPI.</p>
        <!-- BOTOES CARDS PARA MANDAR O PESSOAL PRA DOCUMENTAÇÃO -->
        <div class="row g-3">
          <div v-for="tech in techs" :key="tech.name" class="col-12 col-sm-6 col-md-4">
            <a :href="tech.url" target="_blank" rel="noopener noreferrer"
              class="tech-card p-3 text-decoration-none text-dark d-flex flex-row align-items-center gap-3 h-100"
              :style="{ borderColor: tech.color }">
              <img :src="tech.icon" :alt="tech.name" width="32" height="32">
              <span class="fw-bold" :style="{ color: tech.color }">
                {{ tech.name }}
              </span>
            </a>
          </div>
        </div>
      </div>
    </div>
    <div class="card about-card mt-4">
      <h2 class="about-title text-center mt-4">
        Sobre mim
      </h2>
      <hr>
      <div class="card-body">
        <p class="text-center">Me chamo Henrique dos Santos. Atualmente até a data desse projeto, estou cursando
          Engenharia de software, e iniciando minha carreira como Desenvolvedor FullStack Junior.</p>
        <!-- BOTOES CARDS PARA MANDAR O PESSOAL PRO MEU GIT E PARA O MEU LINKEDIN -->
        <div class="d-flex flex-column flex-sm-row gap-3">
          <a href="https://github.com/HSantos7z" target="_blank" rel="noopener noreferrer"
            class="card tech-card p-3 flex-grow-1 text-decoration-none d-flex flex-row align-items-center justify-content-center gap-3"
            style="border-color: #0d1117;">
            <img :src="githubIcon" alt="github" width="32" height="32">
            <span class="fw-bold" style="color: #0d1117;">Meu Github</span>
          </a>
          <a href="https://linkedin.com/in/henrique-santos-822248268" target="_blank" rel="noopener noreferrer"
            class="card tech-card p-3 flex-grow-1 text-decoration-none d-flex flex-row align-items-center justify-content-center gap-3"
            style="border-color: #0a66c2;">
            <img :src="linkedinIcon" alt="linkedin" width="32" height="32">
            <span class="fw-bold" style="color: #0a66c2;">Meu Linkedin</span>
          </a>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.about-card {
  border: none;
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-sm);
  background-color: var(--bg-card);
}

.about-title {
  color: var(--color-secondary);
  font-weight: 700;
}

.tech-card {
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-sm);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.tech-card:hover {
  transform: translateY(-3px);
  box-shadow: var(--shadow-md);
}

.social-btn {
  border-radius: var(--radius-md);
  padding: 0.7rem 1rem;
  font-weight: 600;
  transition: transform 0.2s ease, opacity 0.2s ease;
}

.social-btn:hover {
  transform: translateY(-2px);
  opacity: 0.92;
}
</style>
