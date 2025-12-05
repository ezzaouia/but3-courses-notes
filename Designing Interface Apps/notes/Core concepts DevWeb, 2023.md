---
type: NoteCard
createdAt: null
viewedAt: 2025-12-05T12:43:14.119Z
---

# Core concepts DevWeb, 2023
## Front Avancé

*   Modern toolchain or tooling

    *   Package manager: NPM
    *   web bundler: vite (autres : esbuild, webpack)
    *   web transpilers: parcel, babel (from modern JavaScript syntax ECMAScript to js)
    *   Command line (a cli)
    *   Safety net: linters, coding styles, code formatters (prettier)
    *   Transformers: babel (Ecmascript), minification

*   JavaScript fundamentals (functions, objects, events, modules, …)

*   Declarative DOM systems, React, Vue, Svelte

*   Compartmentalization: modular and components-based architecture

*   State management

*   Store management

*   Event management

*   Routing

*   Testing (Jest)

*   UI design system and styling (on a utilisé Radix)

## Back Avancé

*   Server-side web programming

*   Introduction to nodejs

*   Meta framework (on a utilisé Astro, il y a autres)

    *   Nextjs on the top of React
    *   Astro on the top of React
    *   Nuxjs on the top of Vuejs
    *   Sveltekit on the top of Svelte
    *   Bun a meta framework

*   Server-side rendering

    *   What is HTTP
    *   Static rendering
    *   Dynamic rendering

*   API backend restful using expressJS

    *   Request / Response objects
    *   Request query
    *   Request body
    *   CRUD
    *   Middlewares
    *   MVC architecture
    *   Routing

*   API backend restful (using supabase - postgres)

*   Social authentification (Google using supabase)

*   Realtime synchronization (using supabase realtime and socketio)

*   Dashboard (datavis)

## Projets Web Interactif front - back

**1) ASUL (j’ai donné un projet starter, on a appliqué les concepts du cours sur ce projet)**

*   Participer à l’implementation de différente partie de l’application

    *   En mode agile, kanban, github Pull request

*   Implémentation une visualisation pour le tableau de board du projet (récupération des données de la base, traitement, et affichage)

**2) Mini ChatGPT (j’ai donné un projet starter qui intégre un modèle d’IA générative, demo en cours ; le reste en temps libre)**

*   Intégrer un canvas (recommendation : [*https://github.com/antvis/G6*](https://github.com/antvis/G6/) ; [*https://g6.antv.antgroup.com/en/examples*](https://github.com/antvis/G6/))

*   Implémenter une interaction coupler avec un éditeur de texte (recommandation : [*https://github.com/ueberdosis/tiptap*](https://github.com/antvis/G6/) ; [*https://tiptap.dev/introduction*](https://github.com/antvis/G6/) )

*   Par exemple, permettre à l'utilisateur de créer des cartes (notes) sur le canvas 

    *   qu'on on double clique sur le canvas, l'éditeur de texte s'affiche en mode overlay (modale)
    *   permettre à l'utilisateur d’ajouter plusieurs cartes sur le canvas
    *   qu'on on double clique sur le carte, l'éditeur de texte s'affiche en mode overlay (modale) avec le contenu de la carte
    *   les cartes seront des rectangles dans le canvas
    *   si vous optez pour G6, les cartes seront des "nodes"

*   Implémenter une interaction avec le serveur Mini ChatGPT (communication via socket io)

    *   Par exemple, permettre à l'utilisateur de mener des questions réponses avec Mini ChatGPT en utilisant le canvas et l'éditeur de texte

**3) Réalité augmentée (j’ai donné un projet starter qui intégre la RA + 8 TP en cours ; le reste en temps libre)**

*   Implémenter des interactions : resize, drag, rotate, pour une forme (hors, sphère) en utilisant (react guestre et spring)
*   Implémenter *un type* d'augmentation : audio, video, text, image, object 3D, ou autre (au choix)

