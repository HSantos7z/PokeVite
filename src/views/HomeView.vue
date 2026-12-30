<script setup>
import { onMounted, reactive, ref, computed } from 'vue';
import ListPokemons from '@/components/ListPokemons.vue';
import CardPokemonSelected from '@/components/CardPokemonSelected.vue';

const urlBasePng = ref("https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/home/");
const pokemons = reactive(ref());
const searchPokemonField = ref("");
const pokemonSelected = ref("");
const loading = ref(false)

onMounted(() => {
  fetch("https://pokeapi.co/api/v2/pokemon?limit=1351&offset=0")
    .then(res => res.json())
    .then(res => pokemons.value = res.results)
})

const pokemonsFiltered = computed(() => {
  if(pokemons.value && searchPokemonField.value){
    return pokemons.value.filter(pokemon=>
      pokemon.name.toLowerCase().includes(searchPokemonField.value.toLowerCase())
    )
  }
  return pokemons.value;
})

const selectPokemon = async (pokemon) =>{
  loading.value = true
  await fetch(pokemon.url)
  .then(res => res.json())
  .then(res => pokemonSelected.value = res)
  .catch(erro => alert(erro))
  .finally(()=> loading.value = false)
}
</script>

<template>
  <main>
    <div class="container-fluid px-3 px-lg-4">

      <div class="row">
        <div class="col-sm-12 col-md-6 col-lg-3 mt-4">
          <CardPokemonSelected
          :key="pokemonSelected?.name || 'empty'"
          :name="pokemonSelected?.name"
          :number="pokemonSelected?.id"
          :types="pokemonSelected?.types"
          :xp="pokemonSelected?.base_experience"
          :height="pokemonSelected?.height"
          :weight="pokemonSelected?.weight"
          :img="pokemonSelected?.sprites?.other?.home?.front_default"
          :loading="loading"
          />
        </div>
        <div class="col-sm-12 col-md-6 col-lg-9 mt-4">
          <div class="card cardList">
            <div class="card-body row">

              <div class="mb-3">
                <label 
                hidden 
                for="searchPokemonField" 
                class="form-label">Pesquisar</label>
                
                <input 
                v-model="searchPokemonField"
                type="text" 
                class="form-control search-input" 
                id="searchPokemonField" 
                placeholder="Pesquisar Pokémons...">
                
              </div>

              <ListPokemons 
              v-for="pokemon in pokemonsFiltered" 
              :key="pokemon.name" 
              :name="pokemon.name"
              :number="pokemon.url.split('/')[6]"
              :urlBasePng="urlBasePng + pokemon.url.split('/')[6] + '.png'" 
              @click="selectPokemon(pokemon)"
              />
            </div>
          </div>
        </div>
      </div>
    </div>
  </main>
</template>

<style scoped>
.cardList{
  max-height: calc(100vh - 165px);
  overflow-y: auto;
  overflow-x: hidden;
  border: none;
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-sm);
  background-color: var(--bg-card);
}

.search-input{
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border);
  padding: 0.65rem 1rem;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.search-input:focus{
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(230, 57, 70, 0.15)
}
</style>