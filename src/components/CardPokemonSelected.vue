<script setup>
const pokemon = defineProps(["name", "xp", "height", 'weight', "img", "loading"])
</script>

<template>
    <div class="cardPokemonSelected" :class="loading ? '' : 'animate__animated animate__flipInY'">
        <img :src="pokemon.img" class="card-img-top" alt="pokemon.name">
        <div class="card-body">
            <h5 class="card-title text-center">{{ pokemon.name }}</h5>
            <hr>
            <div class="row text-center">
                <section class="col">
                    <strong>XP Base: </strong>
                    <span>{{ pokemon.xp }}</span>
                </section>
                <section class="col">
                    <strong>Altura: </strong>
                    <span>{{ pokemon.height ? pokemon.height / 10 : '' }}m</span>
                </section>
                <section class="col">
                    <strong>Peso: </strong>
                    <span>{{ pokemon.weight ? pokemon.weight / 10 : '' }}Kg</span>
                </section>
            </div>
        </div>
    </div>
</template>

<style scoped>
.cardPokemonSelected {
    background: #ffffff;
    background: linear-gradient(0deg, rgba(255, 255, 255, 1) 23%, rgba(0, 0, 0, 1) 50%, rgba(255, 0, 0, 1) 77%);
}
</style>