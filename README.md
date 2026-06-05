# MSRpg - Gestionnaire de Quêtes (Thème RPG)

## PLICHARD Matthew

Bienvenue sur MSRpg, une application de gestion de quêtes gamifiée. Ce projet a été développé dans le cadre du TP de Programmation Web Avancée. On a accès à un vrai journal de quête avec un système de progression, des statistiques de personnage et une interface responsive.

Le choix du projet RPG est tout naturel, étant un grand fan de jeux-vidéos, je trouvais ça plutôt logique + j'ai déjà codé un site web "pro" de mon côté donc ça ajoutait du challenge.

Pour l'installation des dépendances : ```npm install ```

Pour déploiement : ```num run dev -- --host```

Le host permet de le tester aussi sur mobile vu qu'il est réactif

## Historique de Développement (Changelog)

Ce projet a été conçu de manière itérative, en suivant une architecture modulaire :

### Phase 1 : Structure & Logique de base

Mise en place du Board avec 4 états : Available, In Progress, Done, Failed.

Implémentation du système de localStorage pour persister les données.

### Phase 2 : Modularisation

Découpage du code en composants (QuestCard, QuestForm, TopBar, CharacterCard, Modal).

Utilisation des props et emit pour la communication inter-composants.

### Phase 3 : Fonctionnalités Avancées

Ajout d'un moteur de recherche et filtres complexes (Niveau, Type, PO/XP, Tags).

Intégration de vuedraggable pour la gestion intuitive des quêtes sur mobile et desktop.

### Phase 4 : Gamification

Système de niveaux exponentiel et calcul de rangs.

Moteur d'animation fluide avec requestAnimationFrame pour les jauges d'XP et d'Or.

### Phase 5 : Responsive & Polish

Adaptation CSS (dvh, @media queries) pour une expérience mobile "plein écran" naturelle.

Implémentation d'un système de thèmes (Sombre/Clair) avec variables CSS.

## Architecture du projet
Le projet est divisé en composants isolés pour maintenir une base de code propre et évolutive :
App.vue : Orchestrateur principal. Gère l'état global (tab), la logique de sauvegarde et l'agencement des colonnes.

TopBar.vue : Gère la barre de recherche, le menu des filtres et le changement de thème.

CharacterCard.vue : Affiche les stats du joueur (XP, Or, Niveau) avec une animation custom.

QuestCard.vue : Représente une quête unique. Gère l'affichage des tags et le bouton de suppression.


QuestForm.vue : Formulaire d'édition/création avec autocomplétion des tags.
Modal.vue : Composant générique utilisant des Slots pour encapsuler le formulaire.

Stack Technique & Librairies
Framework : Vue 3 (Composition API).
Langage : TypeScript.
Outils de build : Vite.
Bibliothèque externe : vuedraggable (pour le glisser-déposer des quêtes).


## Fonctionnalités implémentées
### Obligatoires
- [x] Tableau de bord : 4 colonnes fonctionnelles.
- [x] Gestion des cartes : Titre, description, niveau, type, récompenses.
- [x] Ajout/Modification : Formulaire complet avec v-model.
- [x] Communication : Utilisation intensive de props et emit (ex: suppression de carte).
- [x] Rendu conditionnel : v-if/v-else pour masquer le bouton supprimer sur les quêtes terminées, changement de badges de couleur.
- [x] Persistance : Sauvegarde et chargement via localStorage.

### Bonus

- [x] Recherche dynamique : Filtrage en temps réel par nom/description.
- [x] Drag & Drop : Déplacement fluide entre les colonnes via vuedraggable.
- [x] Système de Tags : Ajout/suppression de mots-clés.
- [x] Thème Clair/Sombre : Gestion via variables CSS dynamiques.
- [x] Responsive : Design mobile avec effet magnétique (scroll-snap).
- [x] Statistiques : Calcul de niveau RPG avec barre de progression animée.

