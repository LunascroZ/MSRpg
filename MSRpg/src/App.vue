<script setup lang="ts">
import { ref, reactive, watch, onMounted, computed } from 'vue';
import type { Quete } from './types';
import QuestCard from './components/QuestCard.vue';
import QuestForm from './components/QuestForm.vue';
import TopBar from './components/TopBar.vue'; 
import CharacterCard from './components/CharacterCard.vue';
import Modal from './components/Modal.vue';
import draggable from 'vuedraggable';

// Les tags dispo pour les quêtes, utilisés pour le filtrage et la création (on peut en ajouter ici si nécessaire)
const listeTagsGlobaux = [
  'Monstre', 'Magie', 'Donjon', 'Escorte', 'Marchand', 'Exploration', 
  'Assassinat', 'Nuit', 'Solo', 'Coop', 'Craft', 'Collecte', 
  'Boss', 'Énigme', 'Infiltration', 'Survie', 'Temps Limité', 'Événement'
];

// Nos données principales
const toutesLesQuetes = ref<Quete[]>([]);

// La structure de nos colonnes pour le tableau
const colonnes = ref([
  { state: 'Available', title: '🗡️ Disponibles', cssClass: 'disponible', list: [] as Quete[] },
  { state: 'In Progress', title: '⏱️ En cours', cssClass: 'en-cours', list: [] as Quete[] },
  { state: 'Done', title: '☑ Terminées', cssClass: 'terminee', list: [] as Quete[] },
  { state: 'Failed', title: '⛌ Failed', cssClass: 'rate', list: [] as Quete[] }
]);

// État d'affichage
const afficherFormulaire = ref(false);
const idQueteEnCoursDeModif = ref<number | null>(null);

// Calcul des stats du personnage
const totalQuetes = computed(() => toutesLesQuetes.value.length);

const pourcentageCompletion = computed(() => {
  if (toutesLesQuetes.value.length === 0) return 0;
  const termine = toutesLesQuetes.value.filter(q => q.state === 'Done').length;
  return Math.round((termine / toutesLesQuetes.value.length) * 100);
});

// Stats pour le perso 
const xpTotal = computed(() => toutesLesQuetes.value.filter(q => q.state === 'Done').reduce((sum, q) => sum + q.xp, 0));
const orTotal = computed(() => toutesLesQuetes.value.filter(q => q.state === 'Done').reduce((sum, q) => sum + q.gold, 0));
const nbQuetesTerminees = computed(() => toutesLesQuetes.value.filter(q => q.state === 'Done').length);

// Stats affichées sur le haut de chaque colonne 
const calculerOrColonne = (liste: Quete[]) => liste.reduce((sum, q) => sum + q.gold, 0);
const calculerXpColonne = (liste: Quete[]) => liste.reduce((sum, q) => sum + q.xp, 0);

// Gestion du Filtrage
const filtresActuels = ref<any>(null);

const appliquerFiltres = () => {
  if (!filtresActuels.value) return;
  let resultat = toutesLesQuetes.value;
  const f = filtresActuels.value;

  // Filtrage par texte
  if (f.searchQuery?.trim() !== '') {
    const q = f.searchQuery.toLowerCase();
    resultat = resultat.filter(quest => (f.searchInName && quest.name.toLowerCase().includes(q)) || (f.searchInDesc && quest.description.toLowerCase().includes(q)));
  }

  // Filtrage par dropdowns
  if (f.filterLevel !== 'Tous') resultat = resultat.filter(q => q.level === f.filterLevel);
  if (f.filterType !== 'Tous') resultat = resultat.filter(q => q.type === f.filterType);

  // Filtrage par range (XP/Or)
  resultat = resultat.filter(q => q.gold >= f.minGold && (f.maxGold >= 5000 ? true : q.gold <= f.maxGold));
  resultat = resultat.filter(q => q.xp >= f.minXp && (f.maxXp >= 5000 ? true : q.xp <= f.maxXp));

  // Filtrage par tags
  if (f.filterTags?.length > 0) {
    resultat = resultat.filter(q => q.tags && f.filterTags.some((tag: string) => q.tags.includes(tag)));
  }

  // Mise à jour des listes de chaque colonne
  colonnes.value.forEach(col => col.list = resultat.filter(q => q.state === col.state));
};

const recevoirFiltres = (nouveauxFiltres: any) => {
  filtresActuels.value = nouveauxFiltres;
  appliquerFiltres();
};

// Quand on déplace une carte avec Drag & Drop
const onQueteDeplacee = (event: any, nouvelEtat: string) => {
  if (event.added) {
    const quete = toutesLesQuetes.value.find(q => q.id === event.added.element.id);
    if (quete) quete.state = nouvelEtat; 
  }
  appliquerFiltres();
};

// Gestion du Formulaire
const idSuivant = ref(4);
const formulaireQuete = reactive({
  name:'', description: '', level:'Facile', xp: 0, gold:0, state:'Available', type: 'Mission Principale', tags: [] as string[]
});

const ouvrirModale = () => {
  idQueteEnCoursDeModif.value = null;
  Object.assign(formulaireQuete, { name:'', description:'', level:'Facile', xp:0, gold:0, state:'Available', type:'Mission Principale', tags:[] });
  afficherFormulaire.value = true;
};

const editerQuete = (quete: Quete) => {
  idQueteEnCoursDeModif.value = quete.id;
  Object.assign(formulaireQuete, quete);
  formulaireQuete.tags = quete.tags ? [...quete.tags] : []; 
  afficherFormulaire.value = true;
};

const fermerModale = () => {
  afficherFormulaire.value = false;
};

const validerFormulaire = () => {
  if(!formulaireQuete.name) return alert("Il faut un titre, sinon on s'y perd !");
  
  if (idQueteEnCoursDeModif.value !== null) {
    const index = toutesLesQuetes.value.findIndex(q => q.id === idQueteEnCoursDeModif.value);
    if (index !== -1) toutesLesQuetes.value[index] = { id: idQueteEnCoursDeModif.value, ...formulaireQuete, tags: [...formulaireQuete.tags] };
  } else {
    toutesLesQuetes.value.push({ id: idSuivant.value++, ...formulaireQuete, tags: [...formulaireQuete.tags] });
  }
  appliquerFiltres();
  fermerModale();
};

const supprimerQuete = (id: number) => {
  if (confirm("Supprimer cette quête pour de bon ?")) {
    toutesLesQuetes.value = toutesLesQuetes.value.filter(q => q.id !== id);
    appliquerFiltres();
  }
};

// Persistance des données et du thème
const isLightTheme = ref(false);

const changerTheme = () => {
  isLightTheme.value = !isLightTheme.value;
  localStorage.setItem('msrpg-theme', isLightTheme.value ? 'light' : 'dark');
};

onMounted(() => {
  if (localStorage.getItem('msrpg-theme') === 'light') isLightTheme.value = true;
  
  const saved = localStorage.getItem('msrpg-quests');
  if (saved) {
    toutesLesQuetes.value = JSON.parse(saved);
    if (toutesLesQuetes.value.length > 0) idSuivant.value = Math.max(...toutesLesQuetes.value.map(q => q.id)) + 1;
  } else {
    // Liste par défaut si le localstorage est vide
    toutesLesQuetes.value = [
      {id: 1, name: "Problème de pain", description: "Voleur de baguettes.", level: "Facile", xp:100,gold: 400,state: "Available",type:"Mission Annexe", tags: ["Marchand"]},
      {id: 2, name: "Boss Kellorg", description: "Faut l'abattre.", level: "Ultime", xp:5000,gold: 2000,state: "Available",type:"Arène", tags: ["Boss"]}
    ];
  }
  appliquerFiltres();
});

// Sauvegarde automatique dès qu'on change un truc dans la liste
watch(toutesLesQuetes, (newQ) => localStorage.setItem('msrpg-quests', JSON.stringify(newQ)), { deep: true });
</script>

<template>
  <div class="app-wrapper" :class="{ 'light-theme': isLightTheme }">
    
    <TopBar 
      :totalQuests="totalQuetes"
      :completionRate="pourcentageCompletion"
      :isLightTheme="isLightTheme"
      :globalTags="listeTagsGlobaux"
      @toggle-theme="changerTheme"
      @update-filters="recevoirFiltres"
      @nouvelle-quete="ouvrirModale"
    />

    <div class="main-content">
      <div class="board">
        <!-- Notre perso à gauche -->
        <CharacterCard :earnedXp="xpTotal" :earnedGold="orTotal" :questsCompleted="nbQuetesTerminees" />
        
        <!-- Nos colonnes -->
        <div class="column" v-for="col in colonnes" :key="col.state">
          <div class="column-header">
            <h2 class="column-title" :class="col.cssClass">{{ col.title }} <span>({{ col.list.length }})</span></h2>
            <div class="column-stats">
              <span class="stat-badge-col stat-gold">🪙 {{ calculerOrColonne(col.list) }}</span>
              <span class="stat-badge-col stat-xp">✨ {{ calculerXpColonne(col.list) }}</span>
            </div>
          </div>
          
          <draggable v-model="col.list" group="quests" item-key="id" class="cards-zone" ghost-class="ghost-card"
            :animation="200" :delay="200" :delayOnTouchOnly="true" @change="onQueteDeplacee($event, col.state)">
            <template #item="{ element }">
              <QuestCard :quest="element" @edit="editerQuete" @supprimer="supprimerQuete" />
            </template>
          </draggable>
        </div>
      </div>
    </div>

    <Modal v-if="afficherFormulaire" :titreModale="idQueteEnCoursDeModif ? 'Modifier' : 'Nouvelle Quête'" @fermer="fermerModale">
      <QuestForm :questForm="formulaireQuete" :isEditing="idQueteEnCoursDeModif !== null" :availableTags="listeTagsGlobaux" @submit="validerFormulaire" @cancel="fermerModale" />
    </Modal>
  </div>
</template>

<style scoped>
:global(html), :global(body), :global(#app) { margin: 0 !important; padding: 0 !important; height: 100dvh !important; width: 100% !important; overflow: hidden !important; }
.app-wrapper { --bg-color: #121212; --header-bg: #1e1e22; --column-bg: #242428; --card-bg: #2d2d32; --border-color: #38383e; --text-main: #f3f4f6; --text-muted: #9ca3af; --primary: #d32f2f; --primary-hover: #b71c1c; --input-bg: #1e1e22; --gold-color: #fbbf24; --gold-bg: rgba(251, 191, 36, 0.15); --xp-color: #38bdf8; --xp-bg: rgba(56, 189, 248, 0.15); --danger: #ef4444; height: 100dvh; width: 100%; display: flex; flex-direction: column; background-color: var(--bg-color); color: var(--text-main); transition: background-color 0.4s ease, color 0.4s ease; }
.app-wrapper.light-theme { --bg-color: #e5e7eb; --header-bg: #ffffff; --column-bg: #f3f4f6; --card-bg: #ffffff; --border-color: #d1d5db; --text-main: #1f2937; --text-muted: #6b7280; --primary: #0284c7; --primary-hover: #0369a1; --input-bg: #ffffff; --gold-color: #b45309; --gold-bg: rgba(180, 83, 9, 0.1); --xp-color: #0284c7; --xp-bg: rgba(2, 132, 199, 0.1); --danger: #dc2626; }
.main-content { flex: 1; width: 100%; min-width: 0; overflow: hidden; }
.board { display: flex; flex-wrap: nowrap; height: 100%; width: 100%; max-width: 100%; padding: 1.5rem; gap: 1.5rem; box-sizing: border-box; overflow-x: auto; overflow-y: hidden; align-items: stretch; }
.board::after { content: ""; flex: 0 0 1px; }
.column { flex: 0 0 auto; width: 320px; height: 100%; background-color: var(--column-bg); border: 1px solid var(--border-color); border-radius: 12px; padding: 1rem; box-shadow: 0 4px 15px rgba(0,0,0, 0.15); box-sizing: border-box; display: flex; flex-direction: column; }
.column-header { margin-bottom: 1rem; padding-bottom: 10px; border-bottom: 2px solid var(--border-color); display: flex; flex-direction: column; gap: 10px; flex-shrink: 0; }
.column-title { font-size: 1.1rem; margin: 0; text-transform: uppercase; letter-spacing: 1px; color: var(--text-main); display: flex; justify-content: space-between; align-items: center; }
.counter { font-size: 0.8rem; color: var(--text-muted); font-weight: bold; }
.column-stats { display: flex; gap: 8px; }
.stat-badge-col { font-size: 0.8rem; font-weight: 700; padding: 4px 8px; border-radius: 6px; flex: 1; text-align: center; }
.stat-gold { color: var(--gold-color); background: var(--gold-bg); border: 1px solid rgba(251, 191, 36, 0.3); }
.stat-xp { color: var(--xp-color); background: var(--xp-bg); border: 1px solid rgba(56, 189, 248, 0.3); }
.cards-zone { padding-top: 4px; padding-bottom: 4px; display: flex; flex-direction: column; gap: 1rem; flex: 1; overflow-y: auto; padding-right: 4px; }
.board::-webkit-scrollbar { height: 8px; }
.board::-webkit-scrollbar-thumb { background-color: var(--border-color); border-radius: 10px; }
.cards-zone::-webkit-scrollbar { width: 6px; }
.cards-zone::-webkit-scrollbar-thumb { background-color: var(--border-color); border-radius: 10px; }
.ghost-card { opacity: 0.5; background-color: var(--card-bg); border: 2px dashed var(--primary); }
@media (max-width: 850px) { :global(html), :global(body), :global(#app) { height: auto !important; min-height: 100dvh !important; overflow-y: auto !important; overflow-x: hidden !important; } .app-wrapper { height: auto; min-height: 100dvh; } .main-content { overflow: visible; } .board { height: auto; min-height: calc(100dvh - 80px); overflow-y: visible; padding: 1rem; scroll-snap-type: x mandatory; } .column { height: auto; min-height: 70vh; width: 85vw; min-width: 85vw; scroll-snap-align: center; } .cards-zone { overflow-y: visible; } }
@media (max-height: 500px) and (orientation: landscape) { .board { padding: 0.5rem; gap: 0.5rem; } .column { width: 60vw; min-width: 60vw; padding: 0.5rem; } .column-header { margin-bottom: 0.5rem; padding-bottom: 5px; } .column-title { font-size: 0.9rem; } .cards-zone { gap: 0.5rem; } }
</style>