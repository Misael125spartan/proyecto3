<script setup>
import { ref, onMounted, computed } from 'vue'

// --- CONFIGURACIÓN ---
const generations = {
  kanto: { offset: 0, limit: 151 },
  johto: { offset: 151, limit: 100 },
  hoenn: { offset: 251, limit: 135 },
  sinnoh: { offset: 386, limit: 107 },
  unova: { offset: 493, limit: 156 },
  kalos: { offset: 649, limit: 72 },
  alola: { offset: 721, limit: 88 },
  galar: { offset: 809, limit: 96 },
  paldea: { offset: 905, limit: 103 },
};

const typeColors = {
  grass: 'bg-green-500', fire: 'bg-orange-500', water: 'bg-blue-500',
  bug: 'bg-lime-600', normal: 'bg-slate-400', poison: 'bg-purple-600',
  electric: 'bg-yellow-400', ground: 'bg-amber-600', fairy: 'bg-pink-400',
  fighting: 'bg-red-700', psychic: 'bg-pink-500', rock: 'bg-stone-500',
  ghost: 'bg-indigo-800', ice: 'bg-cyan-400', dragon: 'bg-violet-600',
  steel: 'bg-slate-500', dark: 'bg-slate-700', flying: 'bg-sky-400',
};

// --- ESTADO REACTIVO ---
const allPokemons = ref([])
const currentOffset = ref(0)
const searchTerm = ref('')
const selectedRegion = ref('kanto')
const selectedType = ref('all')
const isLoading = ref(false)
const showModal = ref(false)
const selectedPokemon = ref(null)
const weaknesses = ref([])
const currentAudio = ref(null)

const BATCH_SIZE = 40

// --- MÉTODOS ---
const loadMore = async () => {
  isLoading.value = true
  try {
    const res = await fetch(`https://pokeapi.co/api/v2/pokemon?offset=${currentOffset.value}&limit=${BATCH_SIZE}`)
    const data = await res.json()
    const promises = data.results.map(p => fetch(p.url).then(r => r.json()))
    const newPokes = await Promise.all(promises)
    allPokemons.value = [...allPokemons.value, ...newPokes]
    currentOffset.value += BATCH_SIZE
  } catch (e) { console.error(e) }
  isLoading.value = false
}

const changeRegion = async () => {
  allPokemons.value = []
  currentOffset.value = generations[selectedRegion.value].offset
  await loadMore()
}

const filteredPokemons = computed(() => {
  return allPokemons.value.filter(poke => {
    const matchName = poke.name.includes(searchTerm.value.toLowerCase())
    const matchType = selectedType.value === 'all' || poke.types.some(t => t.type.name === selectedType.value)
    return matchName && matchType
  })
})

const openModal = async (pokemon) => {
  selectedPokemon.value = pokemon
  showModal.value = true
  weaknesses.value = [] // Resetear debilidades
  
  // Calcular debilidades
  try {
    const tempWeak = new Set()
    for (const t of pokemon.types) {
      const res = await fetch(t.type.url)
      const data = await res.json()
      data.damage_relations.double_damage_from.forEach(d => tempWeak.add(d.name))
    }
    weaknesses.value = Array.from(tempWeak)
  } catch (e) { console.error(e) }
}

const playCry = (id) => {
  if (currentAudio.value) currentAudio.value.pause()
  currentAudio.value = new Audio(`https://raw.githubusercontent.com/PokeAPI/cries/main/cries/pokemon/latest/${id}.ogg`)
  currentAudio.value.play()
}

const getStatName = (name) => {
  const map = { hp: 'HP', attack: 'ATK', defense: 'DEF', 'special-attack': 'SATK', 'special-defense': 'SDEF', speed: 'SPD' }
  return map[name] || name
}

// Cargar al inicio
onMounted(() => loadMore())
</script>

<template>
  <div class="bg-gray-100 dark:bg-[#101922] text-slate-900 dark:text-white font-display min-h-screen">
    
    <header class="sticky top-0 z-40 bg-white/95 dark:bg-[#121c26]/95 backdrop-blur-xl border-b border-gray-200 dark:border-gray-800 shadow-sm px-4 py-4">
      <div class="max-w-6xl mx-auto flex flex-col gap-4">
        <div class="flex flex-col sm:flex-row items-center gap-4">
          <h1 class="text-3xl font-black tracking-tight text-[#0d7ff2] flex items-center gap-2">
            <span class="material-icons">catching_pokemon</span> Pokedex
          </h1>
          <div class="relative flex-grow w-full">
            <span class="material-icons absolute left-3 top-1/2 -translate-y-1/2 text-gray-400">search</span>
            <input v-model="searchTerm" type="text" placeholder="Buscar Pokémon..." class="w-full bg-gray-100 dark:bg-black/20 border-transparent focus:border-[#0d7ff2] rounded-xl py-3 pl-10 pr-4 outline-none font-bold transition-all" />
          </div>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div class="relative">
            <label class="absolute -top-2 left-3 bg-white dark:bg-[#121c26] px-1 text-[10px] font-bold text-[#0d7ff2] uppercase">Región</label>
            <select v-model="selectedRegion" @change="changeRegion" class="w-full bg-white dark:bg-black/20 border border-gray-200 dark:border-white/10 rounded-xl py-2 pl-3 pr-8 outline-none font-bold text-sm appearance-none cursor-pointer">
              <option v-for="(val, key) in generations" :key="key" :value="key">{{ key.toUpperCase() }}</option>
            </select>
          </div>
          <div class="relative">
            <label class="absolute -top-2 left-3 bg-white dark:bg-[#121c26] px-1 text-[10px] font-bold text-[#0d7ff2] uppercase">Tipo</label>
            <select v-model="selectedType" class="w-full bg-white dark:bg-black/20 border border-gray-200 dark:border-white/10 rounded-xl py-2 pl-3 pr-8 outline-none font-bold text-sm appearance-none capitalize cursor-pointer">
              <option value="all">Todos los tipos</option>
              <option v-for="type in Object.keys(typeColors)" :key="type" :value="type">{{ type }}</option>
            </select>
          </div>
        </div>
      </div>
    </header>

    <main class="max-w-6xl mx-auto p-4 pb-32">
      <div v-if="filteredPokemons.length > 0" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-4">
        <div v-for="poke in filteredPokemons" :key="poke.id" 
             @click="openModal(poke)"
             :class="typeColors[poke.types[0].type.name] || 'bg-gray-500'"
             class="relative p-5 rounded-[2rem] shadow-lg cursor-pointer h-48 overflow-hidden hover:scale-[1.03] transition-transform duration-300 group">
          <div class="relative z-10 flex flex-col h-full justify-between">
            <div>
              <h3 class="text-white font-black text-xl capitalize drop-shadow-md tracking-tight">{{ poke.name }}</h3>
              <span class="text-white/60 font-bold text-sm bg-black/10 px-2 py-0.5 rounded-lg">#{{ poke.id.toString().padStart(3, '0') }}</span>
            </div>
            <div class="flex gap-1.5 flex-wrap w-2/3">
              <span v-for="t in poke.types" :key="t.type.name" class="px-2.5 py-1 bg-white/20 backdrop-blur-md rounded-lg text-[10px] text-white font-bold capitalize border border-white/10 shadow-sm">{{ t.type.name }}</span>
            </div>
          </div>
          <img :src="poke.sprites.other['official-artwork'].front_default" loading="lazy" class="absolute -bottom-2 -right-2 w-36 h-36 object-contain drop-shadow-2xl group-hover:scale-110 transition-transform duration-300 z-0" />
          <span class="material-icons absolute top-4 right-4 text-white/20 text-6xl -rotate-12">catching_pokemon</span>
        </div>
      </div>
      <div v-else class="text-center text-slate-400 py-10 font-bold">No hay resultados</div>

      <div class="mt-12 text-center">
        <button @click="loadMore" :disabled="isLoading" class="px-8 py-4 bg-white dark:bg-gray-800 hover:bg-[#0d7ff2] hover:text-white text-gray-600 dark:text-white rounded-2xl font-black shadow-xl transition-all flex items-center gap-2 mx-auto disabled:opacity-50">
          <span class="material-icons" :class="{'animate-spin': isLoading}">refresh</span> 
          {{ isLoading ? 'Cargando...' : 'Cargar más Pokémon' }}
        </button>
      </div>
    </main>

    <div v-if="showModal && selectedPokemon" class="fixed inset-0 z-50 flex items-center justify-center p-4">
      <div @click="showModal = false" class="absolute inset-0 bg-black/90 backdrop-blur-md"></div>
      <div class="bg-slate-900 w-full max-w-md rounded-[2.5rem] overflow-hidden relative z-10 shadow-2xl border border-white/10 flex flex-col max-h-[85vh]">
        <button @click="showModal = false" class="absolute top-5 right-5 z-20 bg-black/40 hover:bg-white/20 rounded-full p-2 text-white transition-colors"><span class="material-icons">close</span></button>
        
        <div :class="typeColors[selectedPokemon.types[0].type.name]" class="h-56 relative flex flex-col items-center justify-end shrink-0 transition-colors duration-500">
          <span class="absolute top-6 left-8 text-white/20 font-black text-6xl select-none">#{{ selectedPokemon.id.toString().padStart(3, '0') }}</span>
          <img :src="selectedPokemon.sprites.other['official-artwork'].front_default" class="w-52 h-52 object-contain drop-shadow-2xl translate-y-8 z-10" />
        </div>
        
        <div class="pt-12 pb-8 px-8 overflow-y-auto bg-slate-900 flex-1 scrollbar-hide">
          <div class="text-center mb-8">
            <h2 class="text-4xl font-black text-white capitalize mb-3 tracking-tight">{{ selectedPokemon.name }}</h2>
            <div class="flex justify-center gap-2">
              <span v-for="t in selectedPokemon.types" :key="t.type.name" class="px-4 py-1.5 bg-white/20 backdrop-blur-md rounded-full text-white font-bold capitalize text-sm border border-white/10 shadow-sm">{{ t.type.name }}</span>
            </div>
          </div>
          
          <button @click="playCry(selectedPokemon.id)" class="w-full py-4 bg-white/5 hover:bg-[#0d7ff2] border border-white/10 rounded-2xl flex items-center justify-center gap-3 text-white font-bold transition-all mb-8 group active:scale-95">
            <span class="material-icons group-hover:scale-110 transition-transform">volume_up</span> Escuchar Grito
          </button>
          
          <div class="space-y-4 mb-8">
            <h3 class="text-xs font-bold text-slate-500 uppercase tracking-widest flex items-center gap-2"><span class="material-icons text-sm">bar_chart</span> Estadísticas</h3>
            <div v-for="s in selectedPokemon.stats" :key="s.stat.name" class="flex items-center gap-3 text-xs text-white">
              <span class="w-12 uppercase font-bold text-slate-500">{{ getStatName(s.stat.name) }}</span>
              <span class="w-8 text-right font-mono font-bold text-slate-300">{{ s.base_stat }}</span>
              <div class="flex-1 h-2.5 bg-slate-800 rounded-full overflow-hidden border border-white/5">
                <div class="h-full bg-[#0d7ff2] shadow-[0_0_10px_rgba(13,127,242,0.5)]" :style="{ width: Math.min(s.base_stat, 150) / 1.5 + '%' }"></div>
              </div>
            </div>
          </div>
          
          <div>
            <h3 class="text-xs font-bold text-slate-500 uppercase tracking-widest flex items-center gap-2 mb-3"><span class="material-icons text-sm text-red-400">warning</span> Debilidades (x2)</h3>
            <div class="flex flex-wrap gap-2 min-h-[40px]">
              <span v-if="weaknesses.length === 0" class="text-slate-500 text-xs animate-pulse">Analizando...</span>
              <span v-else v-for="w in weaknesses" :key="w" :class="typeColors[w]" class="px-3 py-1 rounded-lg text-xs text-white font-bold capitalize">{{ w }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>