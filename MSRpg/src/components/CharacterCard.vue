<script setup lang="ts">
import { ref, computed, watch } from 'vue';

const props = defineProps<{
  earnedXp: number;
  earnedGold: number;
  questsCompleted: number;
}>();

// Variable d'animation
// On utilise ces variables pour que les nombres défilent proprement à l'écran
const xpAffiche = ref(props.earnedXp);
const orAffiche = ref(props.earnedGold);
const nbQuetesAffiche = ref(props.questsCompleted);

let frameId: number;

// Moteur de l'animation
// Ça permet aux compteurs de monter progressivement au lieu de changer du tout au tout.
const lancerAnimation = () => {
  let encoreEnCours = false;

  // Animation XP
  const ecartXp = props.earnedXp - xpAffiche.value;
  if (Math.abs(ecartXp) > 0.5) {
    xpAffiche.value += ecartXp * 0.08; 
    encoreEnCours = true;
  } else {
    xpAffiche.value = props.earnedXp;
  }

  // Animation Or
  const ecartOr = props.earnedGold - orAffiche.value;
  if (Math.abs(ecartOr) > 0.5) {
    orAffiche.value += ecartOr * 0.08;
    encoreEnCours = true;
  } else {
    orAffiche.value = props.earnedGold;
  }

  // Animation Quêtes
  const ecartQuetes = props.questsCompleted - nbQuetesAffiche.value;
  if (Math.abs(ecartQuetes) > 0.1) {
    nbQuetesAffiche.value += ecartQuetes * 0.2;
    encoreEnCours = true;
  } else {
    nbQuetesAffiche.value = props.questsCompleted;
  }

  if (encoreEnCours) {
    frameId = requestAnimationFrame(lancerAnimation);
  }
};

// Dès que les données changent, on relance l'anim
watch(() => [props.earnedXp, props.earnedGold, props.questsCompleted], () => {
  cancelAnimationFrame(frameId);
  lancerAnimation();
});

// Calcul du niveau
// Formule : Niveau = (1 + racine(1 + 0.08 * XP)) / 2
// C'est pour que les niveaux soient de plus en plus longs à obtenir.
const calculerNiveau = (xp: number) => {
  return Math.floor((1 + Math.sqrt(1 + 0.08 * xp)) / 2);
};

const niveauActuel = computed(() => calculerNiveau(xpAffiche.value));

// Calcul de l'XP pour un niveau donné
const getXpPourNiveau = (lvl: number) => {
  return 50 * (lvl - 1) * lvl;
};

// On calcule les bornes pour la barre de progression
const baseXpNiveauActuel = computed(() => getXpPourNiveau(niveauActuel.value));
const baseXpNiveauSuivant = computed(() => getXpPourNiveau(niveauActuel.value + 1));

// Progression interne à la barre
const xpDansNiveau = computed(() => Math.floor(xpAffiche.value) - baseXpNiveauActuel.value);
const xpNecessaire = computed(() => baseXpNiveauSuivant.value - baseXpNiveauActuel.value);
const pourcentageProgression = computed(() => (xpDansNiveau.value / xpNecessaire.value) * 100);

// Les titres changent selon le niveau
const rangActuel = computed(() => {
  const n = niveauActuel.value;
  if (n < 5)  return { titre: 'Novice', classe: 'rank-novice' };
  if (n < 10) return { titre: 'Explorateur', classe: 'rank-explorer' };
  if (n < 20) return { titre: 'Vétéran', classe: 'rank-veteran' };
  if (n < 35) return { titre: 'Maître', classe: 'rank-master' };
  return { titre: 'Légende Vivante', classe: 'rank-legend' };
});
</script>

<template>
  <div class="character-wrapper">
    <div class="character-card" :class="rangActuel.classe">
      
      <div class="char-header">
        <div class="avatar">🧙‍♂️</div>
        <div class="char-info">
          <h3>Héros de MSRpg</h3>
          <span class="char-rank">{{ rangActuel.titre }}</span>
        </div>
      </div>

      <div class="char-level-section">
        <div class="level-badge">Niv. {{ niveauActuel }}</div>
        
        <div class="xp-container">
          <div class="xp-labels">
            <span>XP</span>
            <span>{{ xpDansNiveau }} / {{ xpNecessaire }}</span>
          </div>
          <div class="xp-bar-bg">
            <div class="xp-bar-fill" :style="{ width: pourcentageProgression + '%' }"></div>
          </div>
        </div>
      </div>

      <div class="char-stats">
        <div class="stat-box gold-box">
          <span class="stat-icon">🪙</span>
          <span class="stat-value">{{ Math.floor(orAffiche) }}</span>
          <span class="stat-label">Or</span>
        </div>
        
        <div class="stat-box quest-box">
          <span class="stat-icon">📜</span>
          <span class="stat-value">{{ Math.floor(nbQuetesAffiche) }}</span>
          <span class="stat-label">Quêtes</span>
        </div>
      </div>

    </div>
  </div>
</template>

<style scoped>
.character-wrapper { flex: 0 0 auto; width: 320px; height: 100%; padding-right: 1rem; }
.character-card { background-color: var(--column-bg); border-radius: 16px; padding: 1.5rem; box-shadow: 0 8px 20px rgba(0,0,0, 0.2); display: flex; flex-direction: column; gap: 1.5rem; border: 3px solid var(--border-color); transition: border-color 0.5s ease, box-shadow 0.5s ease; height: fit-content; }
.rank-novice   { border-color: #9ca3af; }
.rank-explorer { border-color: #22c55e; }
.rank-veteran  { border-color: #3b82f6; }
.rank-master   { border-color: #a855f7; }
.rank-legend   { border-color: transparent; background-image: linear-gradient(var(--column-bg), var(--column-bg)), linear-gradient(135deg, #fbbf24, #f59e0b, #d97706); background-origin: border-box; background-clip: padding-box, border-box; }
.char-header { display: flex; align-items: center; gap: 15px; }
.avatar { font-size: 3rem; background-color: var(--input-bg); width: 70px; height: 70px; display: flex; align-items: center; justify-content: center; border-radius: 50%; border: 2px solid var(--border-color); }
.char-info h3 { margin: 0; font-size: 1.2rem; color: var(--text-main); }
.char-rank { font-size: 0.9rem; color: var(--primary); font-weight: bold; text-transform: uppercase; letter-spacing: 1px; }
.char-level-section { background-color: var(--input-bg); padding: 1rem; border-radius: 12px; border: 1px solid var(--border-color); }
.level-badge { font-size: 1.5rem; font-weight: 900; color: var(--text-main); text-align: center; margin-bottom: 10px; }
.xp-labels { display: flex; justify-content: space-between; font-size: 0.8rem; font-weight: bold; color: var(--text-muted); margin-bottom: 5px; }
.xp-bar-bg { width: 100%; height: 10px; background-color: var(--border-color); border-radius: 5px; overflow: hidden; }
.xp-bar-fill { height: 100%; background-color: var(--xp-color); }
.char-stats { display: flex; gap: 10px; }
.stat-box { flex: 1; background-color: var(--input-bg); border: 1px solid var(--border-color); padding: 1rem 0.5rem; border-radius: 12px; display: flex; flex-direction: column; align-items: center; gap: 5px; text-align: center; }
.gold-box { background: var(--gold-bg); border-color: rgba(251, 191, 36, 0.3); }
.quest-box { background: rgba(34, 197, 94, 0.1); border-color: rgba(34, 197, 94, 0.3); }
.stat-value { font-size: 1.2rem; font-weight: 900; color: var(--text-main); }
.stat-label { font-size: 0.75rem; color: var(--text-muted); font-weight: bold; text-transform: uppercase; }
</style>