<div align="center">

# EvoForge

<h3>Moteur de Monde Agent-Native & Atelier Desktop Local-First Auto-Évolutif</h3>
<p>
  <strong>Décrivez un monde. Un agent le construit, le teste en jeu, l'inspecte et le répare visuellement, puis livre des projets éditables vers Native, WebGPU, Godot et Unreal Engine 5.</strong>
</p>

<p>
  <a href="https://github.com/smallchao/EvoForge/releases"><img src="https://img.shields.io/badge/Version-1.8.0-111111?style=for-the-badge" alt="Version 1.8.0"></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-2f6fed?style=for-the-badge" alt="Windows and macOS">
  <img src="https://img.shields.io/badge/Stack-Rust%20%2B%20Tauri-f36d21?style=for-the-badge" alt="Built with Rust and Tauri">
  <img src="https://img.shields.io/badge/Architecture-100%25%20Local--First-30a46c?style=for-the-badge" alt="100% Local-First">
  <img src="https://img.shields.io/badge/Ship%20To-Native%20%C2%B7%20WebGPU%20%C2%B7%20Godot%20%C2%B7%20UE5-7c3aed?style=for-the-badge" alt="Ship to Native, WebGPU, Godot, UE5">
</p>

<p>
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <strong>Français</strong>
</p>

<p>
  <a href="#why-evoforge">Pourquoi EvoForge</a> ·
  <a href="#world-engine">Moteur de Monde</a> ·
  <a href="#ship-everywhere">Export Multi-Moteurs</a> ·
  <a href="#benchmarks">Benchmarks</a> ·
  <a href="#agent-kernel">Noyau Agent</a> ·
  <a href="#security">Sécurité</a> ·
  <a href="#download">Télécharger</a> ·
  <a href="https://evoforge.cc">Site officiel</a>
</p>

</div>

---

> **Avis de licence :** Ce dépôt héberge les versions compilées, la documentation, les journaux de modifications et le suivi des tickets d'EvoForge. EvoForge n'est **pas** un logiciel open-source ; rien dans ce dépôt n'accorde de licence open-source.

<a id="why-evoforge"></a>
## ⚡ Pourquoi EvoForge

La plupart des outils IA pour le jeu vidéo greffent un LLM sur un éditeur existant via un plugin léger. **EvoForge est conçu de bout en bout en Rust comme un système verticalement intégré**, réunissant un moteur de monde 3D/2D maison et un noyau d'agent local-first auto-évolutif :

```mermaid
flowchart LR
    A([Intention Créative]) --> B[Pipeline Art & Monde 8 Couches<br/><small>Style · Composition · Gameplay · Habillage</small>]
    B --> C[Playtest Moteur Natif<br/><small>Replay Déterministe · Fork de Timeline</small>]
    C --> D[QA Visuelle Automatisée<br/><small>IDs d'Objets · Visibilité · Réparation Locale</small>]
    D -. échec / pire caméra .-> B
    D --> E[Livraison Multi-Moteurs<br/><small>Native · WebGPU · Godot 4 · Unreal 5</small>]
    E --> F([Distillation Skills & Mémoire<br/><small>Évolution Gouvernée</small>])
    F -. réutilisé au prochain cycle .-> B
```

- **Simulation agent-native, pas de génération à l'aveugle :** L'agent pilote le moteur via le même protocole qu'un joueur — bifurquant la timeline, rembobinant, mesurant les IDs d'objets par pixel et les taux de visibilité, réparant les occlusions locales et validant les parcours avant livraison.
- **Passage de relais éditable vers les moteurs commerciaux :** À partir d'une seule recette procédurale, EvoForge produit des exécutables natifs, des jeux WebGPU en fichier unique ainsi que des projets **Godot** et **Unreal Engine 5** prêts à être édités, accompagnés de tests de régression visuelle multi-moteurs.
- **Un agent qui se bonifie avec l'usage :** Après chaque exécution, EvoForge analyse le déroulement, distille les workflows reproductibles en **Skills**, met à jour la **Mémoire** structurée et évite toute dérive grâce à une file de validation, un registre et un mécanisme de rollback.

---

<a id="world-engine"></a>
## 🌍 Moteur de Monde & Pipeline de Production 8 Couches

Écrit en Rust et exécuté nativement sur votre machine, le moteur réunit génération procédurale, rendu temps réel, physique et playtesting automatisé dans un même runtime.

### Capacités Clés du Moteur

| Pilier | Fonctionnalités |
| --- | --- |
| 🏔 **Mondes Procéduraux par Recettes** | Génération déterministe de terrains, routes, quartiers urbains, façades commerciales, intérieurs meublés multi-étages, véhicules, grottes et stations spatiales. |
| ♾ **Espaces Infinis & Bouclés** | Mondes continus chargés en arrière-plan (`g.endless`) avec navmesh asynchrone, et espaces bouclés sans couture (`g.loop`). |
| 🧍 **Capture de Mouvement & Foules** | Locomotion corps entier (course, parkour, escalade, combat, conduite, nage), graphes d'animation squelettique, expressions VRM et évitement parallèle pour des milliers d'agents. |
| 🔥 **Simulation GPU & VFX** | Feu, fumée, fluides, tissus, cheveux, destruction, brouillard volumétrique, météo dynamique, flottabilité et rendu temps réel + path tracing pour images fixes. |
| ⚙️ **Systèmes de Monde Vivants** | Économie de chaîne d'approvisionnement (`g.trade`) avec production, prix, fret et causalité des ruptures ; dynamique véhicule, aérodynamique de vol, combat, cinématiques multipistes (`sequencer`) et rollback netcode. |
| 🔁 **Conçu pour la Vérification Agent** | Fork et rembobinage de timeline, diff de replay déterministe au champ près, linting de règles, playtest automatique et cibles de rendu d'IDs d'objets par pixel (`sight`). |

### Le Pipeline Art & QA Visuelle en 8 Couches

1. **Direction Artistique** — Grammaire unifiée des proportions, palettes, matériaux, éclairages et atmosphères.
2. **Composition Spatiale** — Plans premier/milieu/arrière-plan, lignes directrices, silhouettes et cadrage adapté à la caméra.
3. **Niveaux Guidés par le Gameplay** — Topologie, portées de saut/escalade, couverts et objectifs générés avant l'habillage visuel.
4. **Complétion du Monde** — Ancrage au sol, trottoirs, arbres, flaques, décals, horizons lointains, animations ambiantes et audio spatial.
5. **QA Visuelle & Réparation Automatique** — Rend RGB, profondeur et IDs d'objets depuis des caméras clés et pires angles, détecte occlusions ou surexpositions, répare uniquement les zones autorisées et revérifie dans un processus neuf.
6. **Narration Environnementale** — Histoire du lieu, richesse, climat et événements récents pilotant l'usure, les accessoires et les routines PNJ.
7. **Personnages & Objets Unifiés** — Langage visuel partagé entre personnages, véhicules et décors.
8. **Game Feel (Juice)** — Retours audiovisuels par défaut pour déplacements, impacts, collectes, portes et étapes de mission.

---

<a id="ship-everywhere"></a>
## 🚀 Export Multi-Moteurs

Un seul dossier de jeu (`game.json` + `rules.js` + `check.json`) cible quatre plateformes de livraison avec des frontières transparentes :

| Cible | Sortie | Règles & Simulation | Projet Éditable | Vérification Automatisée |
| --- | --- | --- | --- | --- |
| **Native Desktop** | Exécutable Windows `.exe` / app macOS | Runtime complet Rust + QuickJS | Recette source & hot-reload | Replay headless + captures fenêtre réelle |
| **Web (WebGPU)** | Fichier unique `index.html` (WASM + assets) | Runtime 2D & 3D complet dans le navigateur | Recette source | Vérification WASM & exécution |
| **Godot 4.8** | Projet `project.godot` complet + build Windows | **2D :** Transpilé en GDScript natif (parité 1e-6)<br>**3D :** Extension Rust `evoforge-game-bridge` (`EvoGame`) exécutant `rules.js` nativement, shaders WGSL→Godot vérifiés | Oui — scènes, lumières, caméras, meshes et matériaux | Playthroughs headless Godot & diffs de viewport |
| **Unreal Engine 5.8** | `.uproject` éditable + package Win64 | Runtime C++ natif + bridge pour les recettes quartier/conduite supportées ; scènes 3D générales livrent placement, meshes, lumières et caméras | Oui — Static Meshes, niveaux, lumières et caméras | Vérification UE headless en 3 étapes (import/build/réouverture) + captures offscreen |

---

<a id="benchmarks"></a>
## 📊 Benchmarks Vérifiés & 32 Exemples Jouables

Mesurés face à **Godot 4.8** sur charges identiques (`artifacts/engine-bench/`, référence `2026-12-17`) :

| Benchmark | Moteur EvoForge | Godot 4.8 | Notes |
| --- | --- | --- | --- |
| **Simulation Survivor 2 500 ennemis** (3 min de jeu, évitement) | **8,3 s** (21,6× temps réel) | 66,6 s (2,7× temps réel) | Noyau foule natif parallèle vs grille GDScript |
| **Tours de caisses physiques** (10 tours × 30 étages, 10 s repos) | **Toutes stables** (0 inclinaison, **0,37 ms/step**) | S'effondre au-delà de 12 étages (1,39 ms/step) | Solveur sous-étapes à contraintes souples + contact spéculatif |
| **Démarrage à froid au 1er pas** | **0,08 s** | 0,19 s (headless) | Boucle rapide pour tests pilotés par agent |
| **Hot-Reload des règles** | **< 1 ms** (scène conservée) | Rechargement éditeur / redémarrage headless | Rechargement QuickJS à chaud sans perte d'état |
| **Diagnostic Visuel Agent** | IDs d'objets par pixel, couverture & visibilité natifs | Non intégré | Active la QA visuelle en boucle fermée |

Le dépôt inclut **32 jeux exemples auto-vérifiés** (16 en 3D + 16 en 2D) dotés de `check.json` : logistique spatiale et construction de stations (`lifeline`), infiltration sur toits (`eaves`), conduite automobile (`motorcourt`), combat souls-like (`vigil`), snowboard (`powder`), STR (`ford`), RPG donjon (`undercroft`), etc.

---

<a id="agent-kernel"></a>
## 🧠 Noyau Agent Auto-Évolutif & Atelier Desktop

L'application desktop (**Tauri + Rust**) unifie sessions interactives, objectifs longue durée, automatisations planifiées et essaims multi-agents sur un même runtime.

- **Auto-évolution gouvernée :** La réflexion post-tâche propose des Skills et mémoires ; file d'approbation, registre, sélection et rollback contrôlent ce qui devient durable.
- **Plan unifié de perception et d'action :** Fichiers, terminal, Git, navigateur CDP, contrôle desktop (Computer Use), graphe de code Tree-sitter, LSP, SSH/SFTP, et boîtes à outils 3D, médias, sciences et robotique.
- **Connexions en un clic & protocoles ouverts :** **GitHub, Cloudflare, Supabase** via CLI officielles et OAuth ; **MCP** (stdio & HTTP avec OAuth/PKCE automatique) ; **ACP Registry** pour **Zed** et **JetBrains**.
- **Conçu pour les longues sessions :** 4 thèmes (**Cold Gray**, **Paper**, **Mist**, **Graphite**) × 5 couleurs d'accent × clair/sombre (**40 combinaisons**) et **6 langues d'interface**.

---

<a id="security"></a>
## 🔒 Sécurité, Confidentialité & Limites Transparentes

**100 % Local-First.** Clés API, conversations, mémoires, skills et artefacts restent dans `~/.evoforge`. Rien ne quitte votre machine hormis les appels aux fournisseurs de modèles que vous configurez.

| Plateforme | Isolation OS | Mécanisme de protection |
| --- | --- | --- |
| **macOS** | **Seatbelt** — périmètre d'écriture et blocage réseau imposés par l'OS | Sandbox noyau stricte + validations pour actions sensibles |
| **Windows** | **Job Objects** — confinement de l'arbre de processus et limites de ressources (pas d'isolation fichiers/réseau OS) | Les portes d'approbation sécurisent les frontières non isolées (shell, écriture Git, sous-agents) |

---

<a id="download"></a>
## 📦 Téléchargement & Démarrage Rapide

Téléchargez la dernière version depuis [**GitHub Releases**](https://github.com/smallchao/EvoForge/releases) :

| Plateforme | Paquet | Notes |
| --- | --- | --- |
| **Windows (x64)** | Installeur `.exe` / portable `.exe` | Mise à jour intégrée (`Help → Check for Updates`) |
| **macOS (Apple Silicon)** | Image `.dmg` | Bundle signé avec mises à jour intégrées |

1. **Connectez un modèle** — Choisissez un fournisseur et renseignez votre clé API ou connexion OAuth.
2. **Donnez un objectif** — De *« génère une rue côtière pluvieuse avec voitures conduisibles et exporte vers Godot »* à *« écris les tests et ouvre une PR »*.
3. **Suivez son évolution** — Ouvrez **Skills** et **Evolution** pour examiner, approuver ou annuler ce qu'EvoForge apprend.

---

## 📚 Liens & Retours

- **Site officiel & Téléchargements :** [evoforge.cc](https://evoforge.cc)
- **Versions & Notes de mise à jour :** [GitHub Releases](https://github.com/smallchao/EvoForge/releases)
- **Signaler un bug :** Ouvrez un [Issue](https://github.com/smallchao/EvoForge/issues) en joignant les sorties utiles du panneau **Logs**.
---

<p align="center">
  <sub>EvoForge © 2026 · Non-commercial license · Evolution against forgetting</sub>
</p>
