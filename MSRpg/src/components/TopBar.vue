<script setup lang="ts">
import { ref, computed, watch, onMounted } from 'vue';

const props = defineProps<{
  totalQuests: number;
  completionRate: number;
  isLightTheme: boolean;
  globalTags: string[];
}>();

const emit = defineEmits<{
  (e: 'toggle-theme'): void;
  (e: 'update-filters', filters: any): void;
  (e: 'nouvelle-quete'): void;
}>();

// État des filtres de recherche
const barreRecherche = ref('');
const chercherDansNom = ref(true);
const chercherDansDesc = ref(true);
const niveauChoisi = ref('Tous');
const typeChoisi = ref('Tous');
const tagsSelectionnes = ref<string[]>([]);
const rechercheTag = ref('');
const menuFiltresOuvert = ref(false);

const MAX_LIMIT = 5000; 
const orMin = ref(0);
const orMax = ref(MAX_LIMIT);
const xpMin = ref(0);
const xpMax = ref(MAX_LIMIT);

// Logique des barres de sélection
// On empêche le slider minimum de dépasser le maximum 
watch(orMin, (val) => { if (val > orMax.value) orMin.value = orMax.value; });
watch(orMax, (val) => { if (val < orMin.value) orMax.value = orMin.value; });
watch(xpMin, (val) => { if (val > xpMax.value) xpMin.value = xpMax.value; });
watch(xpMax, (val) => { if (val < xpMin.value) xpMax.value = xpMin.value; });

// Calcule la largeur de la barre colorée pour le style visuel
const styleBarreOr = computed(() => {
  const minPourcent = (orMin.value / MAX_LIMIT) * 100;
  const maxPourcent = (orMax.value / MAX_LIMIT) * 100;
  return { left: `${minPourcent}%`, width: `${maxPourcent - minPourcent}%` };
});

const styleBarreXp = computed(() => {
  const minPourcent = (xpMin.value / MAX_LIMIT) * 100;
  const maxPourcent = (xpMax.value / MAX_LIMIT) * 100;
  return { left: `${minPourcent}%`, width: `${maxPourcent - minPourcent}%` };
});

// Filtre les tags disponibles pour l'affichage dans le menu
const tagsDisponibles = computed(() => {
  return props.globalTags.filter(t => t.toLowerCase().includes(rechercheTag.value.toLowerCase()));
});

// Emission vers app.vue
// Dès qu'un filtre change, on renvoie tout le paquet au parent 
watch([barreRecherche, chercherDansNom, chercherDansDesc, niveauChoisi, typeChoisi, orMin, orMax, xpMin, xpMax, tagsSelectionnes], () => {
  emit('update-filters', {
    searchQuery: barreRecherche.value, 
    searchInName: chercherDansNom.value, 
    searchInDesc: chercherDansDesc.value,
    filterLevel: niveauChoisi.value, 
    filterType: typeChoisi.value, 
    filterTags: tagsSelectionnes.value,
    minGold: orMin.value, 
    maxGold: orMax.value, 
    minXp: xpMin.value, 
    maxXp: xpMax.value
  });
}, { deep: true });

onMounted(() => {
  // On envoie les filtres par défaut au démarrage
  emit('update-filters', {
    searchQuery: barreRecherche.value, 
    searchInName: chercherDansNom.value, 
    searchInDesc: chercherDansDesc.value,
    filterLevel: niveauChoisi.value, 
    filterType: typeChoisi.value, 
    filterTags: tagsSelectionnes.value,
    minGold: orMin.value, 
    maxGold: orMax.value, 
    minXp: xpMin.value, 
    maxXp: xpMax.value
  });
});
</script>

<template>
  <header class="top-bar">
    <div class="left-header">
      <div class="brand-wrapper">
        <svg class="dynamic-logo" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"></path>
          <path d="M12 8l-2 4h4l-2 4"></path>
        </svg>
        <div class="brand-text"><span class="text-ms">MS</span><span class="text-rpg">Rpg</span></div>
      </div>
      
      <div class="global-stats">
        <div class="stat-badge">📝 {{ totalQuests }} Quêtes</div>
        <div class="stat-badge progress-badge">
          <div class="progress-fill" :style="{ width: completionRate + '%' }"></div>
          <span class="progress-text">🏆 {{ completionRate }}% Complété</span>
        </div>
      </div>
    </div>
    
    <div class="search-engine">
      <input type="text" v-model="barreRecherche" class="search-input" placeholder="🔍 Rechercher..." />
      
      <div class="filter-wrapper">
        <button class="filter-toggle-btn" @click="menuFiltresOuvert = !menuFiltresOuvert">⚙️ Filtres</button>

        <div class="filter-dropdown" v-if="menuFiltresOuvert">
          <div class="filter-row">
            <label><input type="checkbox" v-model="chercherDansNom"> Dans le nom</label>
            <label><input type="checkbox" v-model="chercherDansDesc"> Dans la description</label>
          </div>
          <hr class="filter-divider" />
          
          <div class="filter-selects">
            <div class="filter-item">
              <label>Niveau</label>
              <select v-model="niveauChoisi">
                <option value="Tous">Tous</option>
                <option value="Facile">Facile</option>
                <option value="Moyenne">Moyenne</option>
                <option value="Difficile">Difficile</option>
                <option value="Épique">Épique</option>
                <option value="Légendaire">Légendaire</option>
                <option value="Ultime">Ultime</option>
                <option value="???">???</option>
              </select>
            </div>
            <div class="filter-item">
              <label>Type</label>
              <select v-model="typeChoisi">
                <option value="Tous">Tous</option>
                <option value="Mission Principale">Principale</option>
                <option value="Mission Annexe">Annexe</option>
                <option value="Arène">Arène</option>
              </select>
            </div>
          </div>
          
          <hr class="filter-divider" />
          
          <div class="filter-sliders">
            <div class="slider-header">
              <label>PO</label>
              <span class="range-values">{{ orMin }} - {{ orMax >= MAX_LIMIT ? '∞' : orMax }}</span>
            </div>
            <div class="multi-range-slider">
              <div class="slider-track-bg"></div>
              <div class="slider-track-fill" :style="styleBarreOr"></div>
              <input type="range" v-model.number="orMin" min="0" :max="MAX_LIMIT" step="50">
              <input type="range" v-model.number="orMax" min="0" :max="MAX_LIMIT" step="50">
            </div>
          </div>
          
          <div class="filter-sliders mt-2">
            <div class="slider-header">
              <label>XP</label>
              <span class="range-values">{{ xpMin }} - {{ xpMax >= MAX_LIMIT ? '∞' : xpMax }}</span>
            </div>
            <div class="multi-range-slider">
              <div class="slider-track-bg"></div>
              <div class="slider-track-fill" :style="styleBarreXp"></div>
              <input type="range" v-model.number="xpMin" min="0" :max="MAX_LIMIT" step="50">
              <input type="range" v-model.number="xpMax" min="0" :max="MAX_LIMIT" step="50">
            </div>
          </div>
          
          <hr class="filter-divider" />
          
          <div class="filter-item">
            <label>Tags</label>
            <input type="text" v-model="rechercheTag" placeholder="Chercher un tag..." class="search-input-small" />
            <div class="tags-checkbox-list">
              <label v-for="tag in tagsDisponibles" :key="tag" class="tag-checkbox">
                <input type="checkbox" :value="tag" v-model="tagsSelectionnes"> {{ tag }}
              </label>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="header-actions">
      <button class="btn-ajouter-quete" @click="$emit('nouvelle-quete')">
        ➕ Nouvelle Quête
      </button>

      <button class="theme-toggle" @click="$emit('toggle-theme')">
        {{ isLightTheme ? '🌙' : '☀️' }}
      </button>
    </div>
  </header>
</template>

<style scoped>
.top-bar { flex: 0 0 80px; background: var(--header-bg); display: flex; align-items: center; justify-content: space-between; padding: 0 2rem; border-bottom: 1px solid var(--border-color); width: 100%; box-sizing: border-box; transition: background-color 0.4s, border-color 0.4s; }
.left-header { display: flex; align-items: center; gap: 30px; }
.brand-wrapper { display: flex; align-items: center; gap: 10px; cursor: pointer; }
.dynamic-logo { width: 35px; height: 35px; stroke: var(--primary); transition: stroke 0.4s ease, transform 0.3s ease; }
.brand-wrapper:hover .dynamic-logo { transform: translateY(-2px) scale(1.05); }
.brand-text { font-size: 1.6rem; font-weight: 800; letter-spacing: 1px; text-transform: uppercase; display: flex; }
.text-ms { color: var(--text-main); transition: color 0.4s ease; }
.text-rpg { color: var(--primary); transition: color 0.4s ease; }

.global-stats { display: flex; gap: 10px; }
.stat-badge { background: var(--input-bg); border: 1px solid var(--border-color); padding: 6px 12px; border-radius: 8px; font-size: 0.85rem; font-weight: bold; color: var(--text-main); position: relative; overflow: hidden; display: flex; align-items: center; }
.progress-badge { min-width: 130px; justify-content: center; }
.progress-fill { position: absolute; top: 0; left: 0; height: 100%; background: rgba(34, 197, 94, 0.2); transition: width 0.4s ease; z-index: 0; }
.progress-text { position: relative; z-index: 1; }

.search-engine { display: flex; align-items: center; gap: 10px; flex: 1; justify-content: center; }
.search-input { width: 300px; padding: 10px 15px; border-radius: 20px; border: 1px solid var(--border-color); background-color: var(--input-bg); color: var(--text-main); font-size: 0.95rem; outline: none; transition: box-shadow 0.3s, border-color 0.3s; }
.search-input:focus { border-color: var(--primary); box-shadow: 0 0 8px rgba(0,0,0,0.2); }

.filter-wrapper { position: relative; }
.filter-toggle-btn, .theme-toggle { background-color: var(--input-bg); color: var(--text-main); border: 1px solid var(--border-color); padding: 8px 16px; border-radius: 20px; cursor: pointer; font-weight: 600; transition: all 0.3s; }
.filter-toggle-btn:hover, .theme-toggle:hover { border-color: var(--primary); color: var(--primary); }

.filter-dropdown { position: absolute; top: 45px; left: 50%; transform: translateX(-50%); width: 350px; background-color: var(--column-bg); border: 1px solid var(--border-color); border-radius: 12px; padding: 1.5rem; box-shadow: 0 10px 25px rgba(0,0,0,0.5); z-index: 1000; display: flex; flex-direction: column; gap: 10px; }
.filter-row { display: flex; flex-direction: column; gap: 8px; font-size: 0.9rem; color: var(--text-muted); }
.filter-divider { border: 0; height: 1px; background: var(--border-color); margin: 5px 0; }
.filter-selects { display: flex; gap: 15px; }
.filter-item { display: flex; flex-direction: column; gap: 5px; flex: 1; }
.filter-item label { font-size: 0.85rem; font-weight: bold; color: var(--text-muted); }
.filter-item select { padding: 8px; border-radius: 6px; border: 1px solid var(--border-color); background-color: var(--input-bg); color: var(--text-main); width: 100%; }

.filter-sliders { display: flex; flex-direction: column; gap: 8px; }
.slider-header { display: flex; justify-content: space-between; align-items: center; }
.slider-header label { font-size: 0.85rem; font-weight: bold; color: var(--text-muted); }
.range-values { font-size: 0.8rem; font-weight: bold; color: var(--primary); }
.mt-2 { margin-top: 10px; }
.multi-range-slider { position: relative; width: 100%; height: 24px; }
.multi-range-slider input[type="range"] { position: absolute; width: 100%; top: 50%; transform: translateY(-50%); -webkit-appearance: none; appearance: none; background: transparent; pointer-events: none; z-index: 3; margin: 0; }
.multi-range-slider input[type="range"]::-webkit-slider-thumb { -webkit-appearance: none; pointer-events: auto; width: 16px; height: 16px; border-radius: 50%; background: var(--text-main); border: 2px solid var(--primary); cursor: pointer; }
.multi-range-slider input[type="range"]::-moz-range-thumb { pointer-events: auto; width: 16px; height: 16px; border-radius: 50%; background: var(--text-main); border: 2px solid var(--primary); cursor: pointer; }
.slider-track-bg { position: absolute; width: 100%; height: 6px; background-color: var(--border-color); border-radius: 3px; top: 50%; transform: translateY(-50%); z-index: 1; }
.slider-track-fill { position: absolute; height: 6px; background-color: var(--primary); border-radius: 3px; top: 50%; transform: translateY(-50%); z-index: 2; }

.search-input-small { padding: 6px 10px; border-radius: 6px; border: 1px solid var(--border-color); background-color: var(--input-bg); color: var(--text-main); font-size: 0.85rem; width: 100%; box-sizing: border-box; margin-bottom: 5px; }
.tags-checkbox-list { display: flex; flex-direction: column; gap: 4px; max-height: 120px; overflow-y: auto; background-color: var(--input-bg); border: 1px solid var(--border-color); border-radius: 6px; padding: 8px; }
.tags-checkbox-list::-webkit-scrollbar { width: 4px; }
.tags-checkbox-list::-webkit-scrollbar-thumb { background-color: var(--border-color); border-radius: 10px; }
.tag-checkbox { font-size: 0.85rem; color: var(--text-main); display: flex; align-items: center; gap: 8px; cursor: pointer; }
.tag-checkbox input { accent-color: var(--primary); }

@media (max-width: 850px) {
  .top-bar { flex-direction: column; height: auto; padding: 15px; gap: 15px; align-items: stretch; }
  .left-header { flex-direction: column; gap: 10px; align-items: center; }
  .search-engine { width: 100%; flex-wrap: wrap; }
  .search-input { width: 100%; flex: 1; }
  .filter-dropdown { width: 90vw; left: 50%; transform: translateX(-50%); max-height: 60vh; overflow-y: auto; }
  .filter-selects { flex-direction: column; gap: 10px; }
  .theme-toggle { align-self: center; }
}

@media (max-height: 500px) and (orientation: landscape) {
  .top-bar { height: auto; padding: 5px 15px; flex-wrap: wrap; gap: 8px; }
  .left-header { gap: 10px; }
  .brand-text { display: none; } 
  .dynamic-logo { width: 28px; height: 28px; }
  .global-stats { display: none; }
  .search-input { padding: 6px 10px; font-size: 0.85rem; }
  .theme-toggle, .filter-toggle-btn { padding: 4px 10px; font-size: 0.8rem; }
  .filter-dropdown { top: 45px; max-height: 80dvh; overflow-y: auto; }
}

.btn-ajouter-quete {
  background-color: var(--primary);
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 20px;
  cursor: pointer;
  font-weight: bold;
  transition: background-color 0.3s, transform 0.1s;
}

.btn-ajouter-quete:hover {
  background-color: var(--primary-hover);
}

.btn-ajouter-quete:active {
  transform: scale(0.95);
}

/* Ajustement pour mobile */
@media (max-width: 850px) {
  .header-actions { flex-wrap: wrap; justify-content: center; }
}

</style>