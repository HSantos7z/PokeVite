<script setup>
const pokemon = defineProps(["name", "urlBasePng", "number"])
</script>

<template>
  <div class="col-6 col-sm-4 col-md-6 col-lg-3 mb-3">
    <div class="card p-2 h-100 cardListPokemon">
      <div class="d-flex justify-content-between align-items-center mb-1">
        <span class="pokemon-number">#{{ String(pokemon.number).padStart(3, '0') }}</span>
      </div>
      <img :src="urlBasePng" class="card-img-top pokemon-img" :alt="pokemon.name" />
      <p class="text-center fw-bold text-capitalize pokemon-name mb-0 mt-1">{{ pokemon.name }}</p>
    </div>
  </div>
</template>

<style scoped>
.cardListPokemon {
  background: var(--pokeball-gradient);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-sm);
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.cardListPokemon:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-md);
}

.pokemon-number{
  font-size: 0.75rem;
  font-weight: 700;
  color: rgba(255, 255, 255, 0.9);
  background-color: rgba(29, 53, 87, 0.45);
  padding: 2px 8px;
  border-radius: 999px;
}

.pokemon-img{
  height: 110px;
  object-fit: contain;
  transition: transform 0.25s ease;
}

.cardListPokemon:hover .pokemon-img{
  transform: scale(1.08);
}

.pokemon-name{
  color: var(--color-secondary);
  font-size: 0.95rem;
}
</style>