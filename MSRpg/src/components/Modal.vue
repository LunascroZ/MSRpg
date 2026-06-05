<script setup lang="ts">
// On récupère le titre pour la fenêtre, c'est mieux si c'est dynamique
defineProps<{
  titreModale: string;
}>();

// On déclare l'événement pour dire au composant parent de fermer la fenêtre
// Très utile quand on clique sur la croix ou à côté
defineEmits<{
  (e: 'fermer'): void;
}>();
</script>

<template>
  <!-- Le fond sombre qui couvre tout l'écran -->
  <!-- Le .self sur le click permet de ne fermer que si on clique à côté et pas sur le formulaire -->
  <div class="fond-modale" @click.self="$emit('fermer')">
    <div class="contenu-modale">
      
      <div class="entete-modale">
        <h2>{{ titreModale }}</h2>
        <button class="bouton-fermer" @click="$emit('fermer')">❌</button>
      </div>

      <div class="corps-modale">
        <!-- C'est ici qu'on injecte notre formulaire (via le slot) -->
        <slot></slot>
      </div>

    </div>
  </div>
</template>

<style scoped>
.fond-modale {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background-color: rgba(0, 0, 0, 0.7); 
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999;
}

.contenu-modale {
  background-color: var(--column-bg, #242428);
  border: 1px solid var(--border-color, #38383e);
  border-radius: 12px;
  width: 400px;
  max-width: 90vw;
  max-height: 90vh;
  display: flex;
  flex-direction: column;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
  /* Petite animation sympa pour l'arrivée de la modale */
  animation: apparition 0.3s ease-out;
}

.entete-modale {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 20px;
  border-bottom: 1px solid var(--border-color, #38383e);
}

.entete-modale h2 {
  margin: 0;
  font-size: 1.2rem;
  color: var(--text-main, white);
}

.bouton-fermer {
  background: none;
  border: none;
  font-size: 1.2rem;
  cursor: pointer;
  transition: transform 0.2s;
}

.bouton-fermer:hover {
  transform: scale(1.1);
}

.corps-modale {
  padding: 20px;
  overflow-y: auto; /* Si le contenu est trop grand, ça scroll juste dans la modale */
}

@keyframes apparition {
  from { opacity: 0; transform: translateY(-20px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>