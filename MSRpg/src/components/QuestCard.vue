<script setup lang="ts">
import { computed } from 'vue';
import type { Quete } from '../types';

const props = defineProps<{
  quest: Quete;
}>();

// On déclare les événements que ce composant peut envoyer au parent
defineEmits<{
  (e: 'edit', quest: Quete): void;
  (e: 'supprimer', id: number): void;
}>();

// Petite fonction pour retourner la classe CSS selon le niveau
// Ça évite de faire un énorme if dans le template
const getClasseDifficulte = computed(() => {
  switch (props.quest.level) {
    case 'Facile': return 'badge-facile';
    case 'Moyenne': return 'badge-moyenne';
    case 'Difficile': return 'badge-difficile';
    case 'Épique': return 'badge-epique';
    case 'Légendaire': return 'badge-legendaire';
    case 'Ultime': return 'badge-ultime';
    case '???': return 'badge-inconnu';
    default: return 'badge-facile';
  }
});
</script>

<template>
  <article class="card" @click="$emit('edit', quest)">
    <div class="card-header">
      <h2>{{ quest.name }}</h2>
      <span :class="['badge-level', getClasseDifficulte]">Niv. {{ quest.level }}</span>
    </div>
    
    <p class="card-description">{{ quest.description }}</p>
    
    <div class="card-rewards">
      <span>🪙 {{ quest.gold }} PO </span>
      <span>✨ {{ quest.xp }} XP</span>
    </div>
    
    <span class="quest-type">{{ quest.type }}</span>

    <div class="card-tags" v-if="quest.tags && quest.tags.length > 0">
      <span class="tag-pill" v-for="tag in quest.tags" :key="tag">#{{ tag }}</span>
    </div>

    <button 
      v-if="quest.state !== 'Done'" 
      class="bouton-supprimer"
      @click.stop="$emit('supprimer', quest.id)"
    >
      🗑️ Supprimer
    </button>
  </article>
</template>

<style scoped>
.card {
  background-color: var(--card-bg);
  border: 1px solid var(--border-color);
  border-radius: 8px;
  padding: 1.2rem;      
  color: var(--text-main);
  display: flex;
  flex-direction: column;
  gap: 0.8rem;           
  box-sizing: border-box;
  align-items: center;
  flex-shrink: 0;
  width: 100%;
  cursor: pointer;
  transition: transform 0.2s, border-color 0.2s, background-color 0.3s;
}

.card:hover { transform: translateY(-2px); border-color: var(--primary); }
.card-header { display: flex; flex-direction: column; align-items: center; text-align: center; width: 100%; gap: 8px; }
.card-header h2 { font-size: 1.1rem; margin: 0; font-weight: 700; line-height: 1.3; width: 100%; color: var(--text-main); }
.card-description { font-size: 0.9rem; color: var(--text-muted); margin: 0; line-height: 1.4; word-break: break-word; text-align: left; width: 100%; }

.card-rewards { display: flex; gap: 15px; font-size: 0.9rem; font-weight: 600; background-color: var(--input-bg); padding: 6px 10px; border-radius: 6px; width: max-content; }
.card-rewards span { display: flex; align-items: center; gap: 4px; }

.quest-type { font-size: 0.75rem; font-weight: 700; text-transform: uppercase; letter-spacing: 0.5px; color: #38bdf8; background-color: rgba(56, 189, 248, 0.1); padding: 4px 8px; border-radius: 4px; width: max-content; text-align: center; }

/* Badges Niveau */
.badge-level { padding: 4px 12px; border-radius: 20px; font-size: 0.75rem; font-weight: bold; white-space: nowrap; display: inline-block; }
.badge-facile { background-color: #9ca3af; color: white; }
.badge-moyenne { background-color: #22c55e; color: white; }
.badge-difficile { background-color: #3b82f6; color: white; }
.badge-epique { background-color: #a855f7; color: white; }
.badge-legendaire { background-color: #eab308; color: #422006; }
.badge-inconnu { background-color: #ef4444; color: white; }
.badge-ultime { background: linear-gradient(135deg, #a5f3fc, #e0f2fe, #c4b5fd); color: #1e1e22; box-shadow: 0 0 10px rgba(165, 243, 252, 0.8); border: 1px solid #ffffff; text-shadow: 0 0 4px rgba(255,255,255,0.8); }

/* Tags */
.card-tags { display: flex; flex-wrap: wrap; gap: 6px; width: 100%; justify-content: center; margin-top: 5px; }
.tag-pill { font-size: 0.7rem; font-weight: 600; background-color: var(--border-color); color: var(--text-muted); padding: 3px 8px; border-radius: 12px; transition: background-color 0.3s, color 0.3s; }

/* Bouton Supprimer */
.bouton-supprimer {
  margin-top: 10px;
  width: 100%;
  padding: 8px;
  background-color: transparent;
  border: 1px solid var(--danger);
  color: var(--danger);
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
  font-size: 0.85rem;
  transition: background-color 0.2s, color 0.2s;
}

.bouton-supprimer:hover {
  background-color: var(--danger);
  color: white;
}

@media (max-width: 850px) {
  .card { padding: 1rem; gap: 0.6rem; }
  .card-header h2 { font-size: 1rem; }
  .card-description { font-size: 0.85rem; }
}
</style>