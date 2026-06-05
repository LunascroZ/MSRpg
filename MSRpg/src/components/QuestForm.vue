<script setup lang="ts">
import { ref, computed } from 'vue';

// On définit les données qu'on reçoit du parent (App.vue)
const props = defineProps<{
  questForm: {
    name: string;
    description: string;
    level: string;
    xp: number;
    gold: number;
    state: string;
    type: string;
    tags: string[];
  };
  isEditing: boolean;
  availableTags: string[];
}>();

// On définit les actions qu'on renvoie au parent
const emit = defineEmits<{
  (e: 'submit'): void;
  (e: 'cancel'): void;
}>();

// Champ de recherche pour les tags (la barre de recherche locale)
const rechercheTags = ref('');

// Filtre les tags pour l'autocomplétion
// On affiche seulement ceux qui ne sont pas déjà ajoutés à la quête
const tagsFiltres = computed(() => {
  if (!rechercheTags.value) return [];
  const recherche = rechercheTags.value.toLowerCase();
  
  return props.availableTags.filter(tag => 
    tag.toLowerCase().includes(recherche) && !props.questForm.tags.includes(tag)
  );
});

// Ajoute un tag à la liste de la quête
const ajouterTag = (tag: string) => {
  props.questForm.tags.push(tag);
  rechercheTags.value = ''; // On vide la recherche après sélection
};

// Enlève un tag de la liste
const supprimerTag = (tagASupprimer: string) => {
  props.questForm.tags = props.questForm.tags.filter(t => t !== tagASupprimer);
};
</script>

<template>
  <form @submit.prevent="emit('submit')" class="formulaire-style">
    
    <div class="group-field">
      <label for="name">Nom de la quête :</label>
      <input id="name" v-model="questForm.name" type="text" placeholder="Ex: Tuer les rats de la cave"/>
    </div>

    <div class="group-field">
      <label for="description">Description :</label>
      <input id="description" v-model="questForm.description" type="text" placeholder="Description détaillée…"/>
    </div>

    <div class="group-field">
      <label for="level">Niveau :</label>
      <select id="level" v-model="questForm.level">
        <option>Facile</option>
        <option>Moyenne</option>
        <option>Difficile</option>
        <option>Épique</option>
        <option>Légendaire</option>
        <option>Ultime</option>
        <option>???</option>
      </select>
    </div>

    <div style="display: flex; gap: 10px;">
      <div class="group-field" style="flex:1">
        <label for="gold">Or (PO) :</label>
        <input id="gold" v-model.number="questForm.gold" type="number">
      </div>
      <div class="group-field" style="flex:1">
        <label for="xp">XP :</label>
        <input id="xp" v-model.number="questForm.xp" type="number">
      </div>
    </div>

    <div class="group-field">
      <label for="state">Statut :</label>
      <select id="state" v-model="questForm.state">
        <option value="Available"> Disponible</option>
        <option value="In Progress"> En Cours</option>
        <option value="Done"> Terminée</option>
        <option value="Failed"> Échouée</option>
      </select>
    </div>

    <div class="group-field">
      <label for="type">Type :</label>
      <select id="type" v-model="questForm.type">
        <option value="Mission Principale"> Principale</option>
        <option value="Mission Annexe"> Annexe</option>
        <option value="Arène"> Arène</option>
      </select>
    </div>

    <div class="group-field">
      <label>Tags :</label>
      
      <div class="selected-tags-zone" v-if="questForm.tags.length > 0">
        <span class="active-tag" v-for="tag in questForm.tags" :key="tag" @click="supprimerTag(tag)">
          {{ tag }} ✖
        </span>
      </div>

      <div class="tag-search-wrapper">
        <input type="text" v-model="rechercheTags" placeholder="🔍 Chercher un tag..." class="tag-search-input" />
        <div class="tag-suggestions" v-if="tagsFiltres.length > 0">
          <span class="suggestion-tag" v-for="tag in tagsFiltres" :key="tag" @click="ajouterTag(tag)">
            + {{ tag }}
          </span>
        </div>
      </div>
    </div>

    <div class="actions-form">
      <button type="submit" class="bouton-validation">
        {{ isEditing ? 'Enregistrer les modifs' : 'Créer la quête' }}
      </button>

      <button type="button" @click="emit('cancel')" class="bouton-annulation">
        Annuler
      </button>
    </div>
  </form>
</template>

<style scoped>

.formulaire-style { display: flex; flex-direction: column; gap: 1rem; }
.group-field { display: flex; flex-direction: column; gap: 6px; }
.group-field label { font-size: 0.9rem; font-weight: 600; color: var(--text-muted); }

.formulaire-style input[type="text"],
.formulaire-style select,
.formulaire-style input[type="number"] {
  padding: 10px; border: 1px solid var(--border-color); border-radius: 8px;
  background-color: var(--input-bg); color: var(--text-main); font-size: 0.95rem;
  width: 100%; box-sizing: border-box; transition: all 0.3s;
}

/* Styles des tags */
.selected-tags-zone { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 8px; }
.active-tag { background-color: var(--primary); color: white; padding: 4px 10px; border-radius: 12px; font-size: 0.8rem; font-weight: bold; cursor: pointer; }
.active-tag:hover { background-color: var(--primary-hover); text-decoration: line-through; }

.tag-suggestions { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 8px; padding: 10px; background-color: var(--card-bg); border: 1px solid var(--border-color); border-radius: 8px; }
.suggestion-tag { background-color: var(--border-color); color: var(--text-main); padding: 4px 10px; border-radius: 12px; font-size: 0.75rem; cursor: pointer; }

/* Boutons */
.bouton-validation { padding: 12px; background-color: var(--primary); color: white; border: none; border-radius: 8px; font-weight: bold; cursor: pointer; }
.bouton-annulation { padding: 10px; background-color: transparent; color: var(--text-muted); border: 1px solid var(--border-color); border-radius: 8px; cursor: pointer; }
</style>