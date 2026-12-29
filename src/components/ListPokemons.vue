<script setup>
const pokemon = defineProps(["name", "urlBasePng"])
</script>

<template>
  <div class="col-4 mb-3">
    <div class="card p-2 h-100 cardListPokemon">
        <p class="text-center text-white font-weight-bold">{{pokemon.name}}</p>
        <img 
        :src="urlBasePng" 
        class="card-img-top" 
        alt="..."
        />

    </div>
  </div>
</template>

<style scoped>
.cardListPokemon{
    background: #ffffff;
    background: linear-gradient(0deg, rgba(255, 255, 255, 1) 23%, rgba(0, 0, 0, 1) 50%, rgba(255, 0, 0, 1) 77%);
    cursor: pointer;
}
.cardListPokemon img:hover{
    transform: translateY(-6px) scale(1.08);
}
</style>