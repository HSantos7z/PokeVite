<script setup>
const pokemon = defineProps(["name", "number", "types", "xp", "height", 'weight', "img", "loading"])
</script>

<template>
    <div class="card cardPokemonSelected h-100 fade-slide-in">
        <div class="card-img-wrapper">
            <span v-if="pokemon.number" class="detail-number">
                #{{ String(pokemon.number).padStart(3, '0') }}
            </span>
            <img v-if="pokemon.name" :src="pokemon.img" class="detail-img" :alt="pokemon.name" />
            <img v-else src="@/assets/egg_pokemon.png" class="detail-img egg-img" alt="Ovo pokemon" />
        </div>

        <div class="card-body detail-body text-center">
            <template v-if="pokemon.name">
                <h4 class="detail-name text-capitalize mb-2"> {{ pokemon.name }} </h4>
                <div class="d-flex justify-content-center gap-2 mb-3 flex-wrap">
                    <span v-for="item in pokemon.types" :key="item.type.name" class="type-badge text-capitalize">
                        {{ item.type.name }}
                    </span>
                </div>
                <div class="stats-grid">
                    <div class="stat-box">
                        <span class="stat-label">XP base: </span>
                        <strong class="stat-value"> {{ pokemon.xp ?? '-' }} </strong>
                    </div>
                    <div class="stat-box">
                        <span class="stat-label">Altura: </span>
                        <strong class="stat-value"> {{ pokemon.height ? pokemon.height / 10 : '-' }}m </strong>
                    </div>
                    <div class="stat-box">
                        <span class="stat-label">Peso: </span>
                        <strong class="stat-value">{{ pokemon.weight ? pokemon.weight / 10 : '-' }}kg</strong>
                    </div>
                </div>
            </template>
            <template v-else>
                <h5 class="detail-name mb-2">Selecione um Pokémon</h5>
                <p class="text-muted small mb-0">
                    Clique em um card da lista para ver os detalhes aqui.
                </p>
            </template>
        </div>
    </div>
</template>

<style scoped>
.cardPokemonSelected {
    background: var(--pokeball-gradient);
    border: 1px solid var(--color-border);
    border-radius: var(--radius-lg);
    box-shadow: var(--shadow-sm);
    overflow: hidden;
}

.card-img-wrapper {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1.5rem 1rem 0.5rem;
    min-height: 280px;
}

.detail-number {
    position: absolute;
    top: 12px;
    left: 12px;
    font-size: 0.8rem;
    font-weight: 700;
    color: #ffffff;
    background-color: rgba(29, 53, 87, 0.55);
    padding: 3px 10px;
    border-radius: 999px;
}

.detail-img {
    max-height: 260px;
    width: 100%;
    object-fit: contain;
}

.detail-body {
    background-color: var(--bg-card);
    border-top: 4px solid var(--color-secondary);
    padding: 1.25rem;
}

.detail-name {
    color: var(--color-secondary);
    font-weight: 700;
}

.type-badge {
    background-color: var(--color-secondary);
    color: #ffffff;
    font-size: 0.75rem;
    font-weight: 600;
    padding: 4px 12px;
    border-radius: 999px;
}

/* estilização dos dados */

.stats-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
}

.stat-box {
    background-color: var(--bg-page);
    border-radius: var(--radius-sm);
    padding: 8px 4px;
    display: flex;
    flex-direction: column;
}

.stat-label {
    font-size: 0.7rem;
    color: var(--color-text-muted);
}

.stat-value {
    font-size: 0.9rem;
    color: var(--color-secondary);
}

/* animação do card */

@keyframes fadeSlideIn {
    from {
        opacity: 0;
        transform: translateY(10px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.fade-slide-in{
    animation: fadeSlideIn 0.3s ease;
}
</style>