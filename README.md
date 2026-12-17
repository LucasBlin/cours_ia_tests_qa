# Automatiser le développement avec l’IA : tests & chaîne de QA — Master IA

Présentation Reveal.js locale pour des étudiants de master. Le cours est calibré pour **1 h 40 (100 min)**, entièrement théorique, avec deux exercices courts en binôme. Il s’appuie sur des cas d’usage et retours d’expérience **anonymisés** d’une startup SaaS B2B de création vidéo qui livre au quotidien avec des *coding agents*.

Il fait suite aux cours « Architectures & patterns des systèmes agentiques » (`../cours_systemes_agentiques`) et « MCP & A2A » (`../cours_mcp_a2a`). La mise en production d’un système IA est traitée dans le cours « Déploiement & industrialisation » (`../cours_deploiement_cicd`).

Les diapositives de retour d’expérience portent un bandeau « Retour d’expérience » (classe `section.rex` dans `custom.css`). Les autres posent le cadre général. La terminologie technique conserve les termes anglais standards (*oracle*, *flaky tests*, *mutation testing*, *property-based testing*, *code review*, *quality gate*, *worktree*, *skills*).

## Plan (1 h 40 · 100 min)

- **Introduction** (5 min · S1–S4) : objectifs, plan, contexte anonymisé de la startup
0. **Le problème** (8 min · S5–S9) : feedback loop, ce que l’IA change, problème de l’oracle (5 sources : *Specified*, *Derived*, *Implicit*, *Property-based*, *Human* illustrées par des cas SaaS vidéo)
1. **Générer des tests** (15 min · S10–S17) : *Compléter / Caractériser / Spécifier*, boucle génère → exécute → corrige, contexte et prompt (billing), test faible vs utile (limite média 300 MB), pièges (dont mocks menteurs), *reward hacking*, résultats de recherche (TestPilot, ChatUniTest, TestGen-LLM, CoverUp, ACH)
2. **Juger les tests** (12 min · S18–S23) : *coverage* et ses limites, *mutation testing*, la mutation comme juge, *property-based testing* (`fast-check` sur le *seat gating*), *flaky tests* (Google + politique `--fail-on-flaky-tests` / Stripe `429`)
3. **Du ticket à la feature : la QA automatisée** (22 min · S24–S31, REX) : chaîne complète en *worktree*, ticket exécutable & *self-QA* à 3 sources, preuve vidéo automatisée (`demo.mp4` + QC visuel), Playwright (`TEST_IDS`), limites & piège SHA-256 / score minimum, *quality gate* CI (`Biome`, `tsgo`, checks maison), exercice 5 min « scénario de démonstration »
4. **Risques et goulot humain** (12 min · S32–S37, REX) : risques réels dans les PR (gros diffs, mocks menteurs, *silent defensive fallbacks*, *slopsquatting*), SAST & surface, protéger les tests & *Maker ≠ Checker*, l’humain reste le goulot, alléger la *code review* (discipline PR + *AI code review*)
5. **Règles et coûts** (13 min · S38–S43, REX) : où placer une règle (`AGENTS.md`, `SKILL.md`, *hook/gate*), skills de Matt Pocock, vrai skill QA anonymisé + capitalisation des pièges, coût poste vs CI (E2E = 81 % du coût CI, CI graduelle, 21 shards E2E, `force:ci`), répartition poste vs CI
6. **Propositions** (10 min · S44–S47) : progression par niveaux (0 → 4), politique d’usage & indicateurs, question de conception 5 min en binôme
- **Conclusion** (3 min · S48–S50) : à retenir, ressources & pistes de mémoire, questions

Total : **100 min (1 h 40)** · **50 diapositives**, notes orateur sur chacune.

Les schémas sont des SVG en ligne dans `index.html`, stylés par les classes `.dg` de `custom.css` (accent jaune `--accent` et ambre foncé `--accent-dark`).

## Lancer

```bash
npm install
npm start
```

Ouvrir http://localhost:8003. Appuyer sur **S** pour les notes orateur. La présentation et ses dépendances sont locales après installation.

## Avant la séance

### À compléter par Lucas (10 diapositives REX)

Les notes de ces 10 diapositives contiennent une ligne « À compléter par Lucas » pour tes anecdotes personnelles et ordres de grandeur d’équipe :

- **4** · Contexte des retours d’expérience : taille d’équipe, depuis quand les agents sont utilisés, déclic initial
- **25** · La chaîne complète, du ticket au merge : outillage exact, temps ticket → merge, étape la plus dure à automatiser
- **26** · Un ticket qu’un agent peut exécuter : ticket réel anonymisé avant/après mise au format
- **27** · La preuve vidéo automatisée : où la vidéo est postée, temps de mise en place, bug attrapé grâce à la vidéo
- **29** · Ce que la vidéo prouve, et ses limites : cas où la vidéo semblait bonne mais le code cachait un problème
- **33** · Risques du code généré dans les PR : premier risque matérialisé, exemple de PR problématique, parade adoptée
- **36** · L’humain reste le goulot : quand et comment la code review est devenue le goulot
- **37** · Alléger la code review sans retirer l’humain : gabarit de PR, taille max réelle, gain de temps ressenti
- **41** · Un skill de QA versionné : évolution de vos skills et processus d’ajout d’une nouvelle règle
- **42** · Coût : l’IA sur le poste, et les E2E ciblés en CI : ordres de grandeur mensuels avant/après

### Vérifié (30/11/2026) et points à surveiller

- Études confirmées : Barr et al. 2015, Inozemtseva & Holmes 2014, Just et al. 2014, Petrović et al. 2021, TestPilot (70,2 %), TestGen-LLM (75/57/25 %, 73 % acceptés), CoverUp (80 % vs 47 %), ACH (73 % acceptés), Pearce et al. (~40 %), Spracklen et al. (5,2 % / 21,7 %), Google flaky tests (1,5 % / 16 %), Claude 3.7 Sonnet system card, options Playwright (`video`, `trace`, `screenshot`, reporter `html`).
- À revérifier avant la séance (évoluent vite) : skills de Matt Pocock (`github.com/mattpocock/skills` — `grill-with-docs`, `tdd`, `code-review`, `pr`, `retro`, vérifiés le 30/11/2026) et liste des outils compatibles `SKILL.md`.
