# CLAUDE.md

Guide pour Claude Code (et tout autre LLM) travaillant sur ce projet.
Le lire **en entier** avant toute modification.

---

## 🎯 Projet

Dashboard **single-file** pour analyser les exports CSV Emporia Energy (1SEC / 1MIN / 15MIN / 1H / 1DAY).
Tout tourne côté navigateur, sans backend, sans build step.

- **Fichier principal** : `dashboard.html` (~2200 lignes, tout inline)
- **Données d'exemple** : `309064-Beauvallon-1MIN.csv`, `309064-Beauvallon-1SEC.csv`
- **Doc fonctionnelle utilisateur** : `readme.md`
- **Roadmap** : `plan.md`
- **Ce document** : conventions techniques + gotchas

---

## 🛠 Stack (tout via CDN, rien à installer)

| Lib            | Version | Rôle                                            |
|----------------|---------|-------------------------------------------------|
| Apache ECharts | 5.4.3   | Graphiques canvas (timeline, pie, phases)       |
| Tailwind CSS   | 3 (CDN) | Styling (dark, glassmorphism, responsive)       |
| PapaParse      | 5.4.1   | Parsing CSV streaming                           |
| Lucide Icons   | latest  | Icônes SVG                                      |
| API Tempo      | public  | `https://www.api-couleur-tempo.fr/api/jourTempo/YYYY-MM-DD` |

Aucun `npm install`. Aucun bundler. Pour tester : **ouvrir `dashboard.html` dans un navigateur**, c'est tout.

---

## 🗺 Plan du fichier `dashboard.html`

| Zone approx. | Contenu |
|--------------|---------|
| 1 → 55       | `<head>`, CDN, styles inline custom (scrollbar, tooltips, hover-panel) |
| 56 → 450     | Header HTML, zone d'upload, KPIs, sélecteurs Tempo/Price, filtres, simulation panel |
| 450 → 520    | Conteneurs charts (`timeline-wrapper`, `pie-chart`, `phases-chart`) + tableau stats + overlay aide |
| 520 → 545    | Constantes globales (`PALETTE`, `PHASE_COLORS`) |
| 547 → 578    | **État global JS** (important, voir plus bas) |
| 580 → 665    | Module **Tempo** (constantes tarifs, `getTempoInfo`, `fetchTempoDayColors`, `buildTempoMarkAreas`) |
| 665 → 830    | Chargement CSV (`handleFile`, `processData`, `handleSolarFile`, `processSolarData`) |
| 830 → 945    | Module **Simulation** (toggle, slider, `getSimShiftedData`, `getSolarValueAt`) |
| 945 → 975    | Formatters de dates |
| 975 → 1115   | Toggles UI (stacked, normalized, compare, distribution, help, fullscreen) + **filtres/pills** |
| 1115 → 1150  | Découpage zone visible (`getVisibleDataSlice`, `getEffectiveVisibleData`) |
| 1150 → 1410  | **`updateStats()`** — cœur du recalcul : KPIs, coût Tempo, solaire, détail simulation, badge timeline |
| 1410 → 1470  | `renderStatsTable` + `sortTable` |
| 1470 → 1865  | **`renderTimeline()`** — la plus grosse fonction, séries + comparaison + sim + markAreas Tempo + tooltip invisible + panel custom |
| 1865 → 1965  | `computeOffsetPoints`, `renderPie` (avec toggle barres) |
| 1965 → 2020  | `renderPhases` |
| 2020 → 2090  | `zoomTo24h`, `zoomToHours(h)`, `resetZoom` |
| 2090 → 2135  | Export CSV (`downloadVisibleData`) |
| 2135 → 2198  | Bindings clavier (flèches, Shift, Enter, `?`, Espace), drag-drop, hover-panel, `window.resize` |

---

## 🔑 État global — à connaître par cœur

```javascript
// Charts
let timelineChart, pieChart, phasesChart;

// Data
let currentData = null;   // { data, headers, circuits, subCircuits, mains, timeLabels }
let solarData  = null;    // { timeMap: Map<ms, kW>, fileName }

// Toggles d'affichage
let isStacked     = false;  // pile les courbes du timeline
let isNormalized  = false;  // % du total instantané (force empilé)
let isPieMode     = true;   // camembert ↔ barres horizontales
let comparisonOffset = 0;   // 0 = off, 1 = J-1 (S-1 a été retiré)
let comparisonView   = 0;   // 0 = Les deux, 1 = Actuel, 2 = J-1 (touche Espace cycle)

// Filtres circuits
let selectedCircuits = new Set();  // persisté dans localStorage

// Tri du tableau
let tableSortState = { col: 'total', asc: false };

// Survol / tooltip custom
let hoveredSeriesName = null;      // série actuellement mise en avant
let currentMouseYValue = null;     // valeur Y sous le curseur (pixel → unité via convertFromPixel)

// Simulation de décalage
let simMode = false;
let simCircuit = null;             // clé complète du circuit (ex: "Kitchen-Beauvallon-cuisine/four")
let simOffsetMinutes = 0;
let simSliderDebounceTimer = null;
let simSeriesActive = false;       // ← IMPORTANT : true quand les séries sim avec IDs existent dans le chart

// Tempo (EDF)
let tempoEnabled = true;
let tempoDayColors = {};           // { 'YYYY-MM-DD': 'bleu'|'blanc'|'rouge' }
```

---

## 🎨 Palette et couleurs

- `PALETTE[19]` (ligne ~539) : 19 couleurs distinctes appliquées **dans l'ordre des sous-circuits**.
  - Index = `currentData.subCircuits.indexOf(c)`
  - Utiliser **toujours** `getCircuitColor(c)` pour garantir la cohérence pill ↔ courbe ↔ pie ↔ table.
- `PHASE_COLORS[3]` : A = rouge, B = bleu, C = vert (convention électricien).
- `TEMPO_BAND_COLORS` : rgba très transparent pour les markAreas, ne pas augmenter l'opacité (les courbes deviennent illisibles).

---

## 🏷 Conventions de nommage des circuits

Trois représentations d'un même circuit, **ne pas confondre** :

| Fonction | Retour | Usage |
|----------|--------|-------|
| `c` (brut)                 | `"Kitchen-Beauvallon-cuisine/four"`  | Clé identifiant dans le code (arrays, Set, Maps) |
| `getCircuitLegendName(c)`  | `"Kitchen-cuisine/four"` (sans `Beauvallon-`) | Clé ECharts `series.name` + `legend.selected` |
| `getCircuitDisplayName(c)` | `"cuisine/four"`                     | Affichage UI (pills, tableaux, tooltip) |

> **Règle** : jamais utiliser le display name pour indexer. Il n'est pas unique (collisions possibles).

---

## 🧩 Patterns critiques à respecter

### 1. Partial `setOption` vs full reset
```javascript
// Full reset (perd zoom, recrée tout) — à éviter pendant un hover / slider
timelineChart.setOption(option, true);

// Merge mode (préserve zoom) — préféré pour updates ciblés
timelineChart.setOption({ series: [...] }); // pas de 2ᵉ arg
```
Pour cibler une série précise en merge mode, lui donner un `id` stable :
```javascript
{ id: 'sim-shifted', name: '...', type: 'line', data: [...] }
```
C'est ce qui permet au slider de simulation de ne pas tout redessiner.

### 2. Flag `simSeriesActive` — ne pas le supprimer
Le slider essayait de faire un partial update sur une série inexistante (offset=0 → pas de série sim rendue). Résolu avec ce flag :
- `false` au départ et après reset → prochain mouvement déclenche un `renderTimeline()` complet qui crée les séries avec leurs IDs.
- `true` une fois les séries créées → les mouvements suivants utilisent le partial `setOption` (fluide).

### 3. Ghost series pour `markArea` Tempo
Bug historique : quand l'utilisateur masquait la VMC (via légende), les bandes HC/HP Tempo disparaissaient aussi.
Cause : le `markArea` était attaché à `series[0]` qui pouvait être filtrée.
Fix : série dédiée invisible, jamais touchée par la légende :
```javascript
series.unshift({
  id: 'tempo-bands', name: '__tempo_bands',
  type: 'line',
  data: currentData.timeLabels.map(() => null),
  silent: true, showSymbol: false,
  lineStyle: { width: 0, opacity: 0 },
  z: 0,
  markArea: { silent: true, data: tempoAreas }
});
```
> **Ne jamais** déplacer le markArea vers une autre série.

### 4. Tooltip invisible + panel flottant
Le tooltip ECharts du timeline est rendu invisible :
```javascript
extraCssText: 'opacity:0;width:1px;height:1px;overflow:hidden;pointer-events:none'
```
Mais son `formatter` est appelé normalement. Le HTML généré est **aussi** poussé dans `<div id="hover-panel">` positionné `position:fixed; right:20px` en dehors du graphique.
Avantages : ne masque jamais la courbe, hauteur libre, style totalement indépendant.
Ne pas essayer de « réactiver » le tooltip natif — les deux mécanismes entreraient en conflit.

### 5. Frontière du jour Tempo à 06:00
Un jour Tempo va de **06:00 à 06:00** du lendemain (pas minuit à minuit).
Donc pour toute heure `< 6`, la couleur à appliquer est celle du **jour calendaire précédent**.
```javascript
const tempoDate = new Date(d);
if (d.getHours() < 6) tempoDate.setDate(tempoDate.getDate() - 1);
```
Appliqué à **trois endroits** :
- `getTempoInfo()` (calcul tarif)
- `fetchTempoDayColors()` (quelles dates demander à l'API)
- `buildTempoMarkAreas()` (segmentation HC/HP)

### 6. Préservation du zoom lors des re-renders
```javascript
let savedZoom = null;
if (timelineChart.getOption()) {
  const z = timelineChart.getOption().dataZoom?.[0];
  if (z) savedZoom = { start: z.start, end: z.end, startValue: z.startValue, endValue: z.endValue };
}
// ... setOption ...
if (savedZoom) timelineChart.dispatchAction({ type: 'dataZoom', ...savedZoom });
```
Toute nouvelle fonction qui redessine doit faire ça.

### 7. Facteur de conversion kW → kWh
Selon la granularité du CSV :
```javascript
const isMin = visibleData[0][currentData.headers[0]].includes(':');
const consFactor = isMin ? (1/60) : 1;  // 1 min → 1/60 h; agrégé 1h/1j → tel quel
```
Bug historique : `renderPie()` oubliait le `consFactor` et affichait des valeurs incohérentes avec le tableau. **Toujours** appliquer quand on passe de kW à kWh.

### 8. Zone visible en présence de J-1
`getVisibleDataSlice()` donne la plage courante.
`getEffectiveVisibleData()` l'étend vers l'arrière si `comparisonView === 2` (affichage J-1 seul) pour que les stats reflètent les points réellement visibles après le shift.
**Tout calcul de coût / stats** doit passer par `getEffectiveVisibleData()`, pas directement par `getVisibleDataSlice()`.

### 9. Re-rendu des icônes Lucide
Après toute injection HTML dynamique contenant `data-lucide="..."`, appeler :
```javascript
lucide.createIcons();
```
Sinon les icônes restent des `<i>` vides.

---

## 📐 Fonctions clés — à connaître

| Fonction | Rôle | Appelée par |
|----------|------|-------------|
| `processData(results)`        | Parse CSV, classe les circuits, init filtres, restaure localStorage | `handleFile` |
| `renderCharts()`              | Orchestre timeline + pie + phases | Après chaque changement de data |
| `renderTimeline()`            | Construit les séries, markAreas, tooltip formatter | `renderCharts`, toggles |
| `renderPie()`                 | Camembert ou barres selon `isPieMode`, zone visible | `renderCharts`, datazoom |
| `renderPhases()`              | Mains A/B/C avec couleurs fixes | `renderCharts` |
| `renderStatsTable(data)`      | Tableau trié, Min/Moy/Max/Total/%/Coût | `updateStats` |
| `updateStats()`               | **Cœur** : KPIs, badge, Tempo détaillé, simulation détaillée, table | `datazoom`, filtres, sim |
| `updateChartVisibility()`     | Dispatch `legendSelect/Unselect` depuis `selectedCircuits` | toggles pills, selectAll, isolation |
| `getVisibleDataSlice()`       | Slice du dataset sur la fenêtre dataZoom | partout dans le calcul "visible" |
| `getEffectiveVisibleData()`   | Slice adapté au mode J-1 seul | `updateStats`, `renderPie` |
| `getCircuitValue(row, c)`     | Helper safe pour lire une valeur | partout |
| `getSimShiftedData(c, hours)` | Retourne le tableau de valeurs décalées pour un circuit | simulation |
| `getSolarValueAt(ts)`         | Interpolation simple (nearest-minute) sur `solarData.timeMap` | stats, sim |
| `getTempoInfo(ts)`            | `{ dayColor, isHC, price, dateStr, hour }` | stats, tooltip, markAreas |
| `buildTempoMarkAreas()`       | Génère les rectangles ECharts pour fond HC/HP par couleur | `renderTimeline` |
| `computeOffsetPoints(days)`   | Nb de points ≈ N jours (lit l'intervalle du CSV) | J-1 |
| `computeIntervalMinutes()`    | Intervalle en minutes entre 2 samples | simulation |
| `persistSelection()`          | Sauve `selectedCircuits` dans localStorage | toggles pills |
| `formatDateTime(v)` / `...Full(v)` | Formatters adaptatifs selon la plage du fichier | axes + tooltip |

---

## ⚠ Gotchas & pièges passés

1. **Ne pas appeler `setOption(opt, true)` pendant un drag de slider** → re-render complet, laggy et perd le zoom. Utiliser partial update par `id`.
2. **Labels de largeur variable** dans des barres horizontales flex = le conteneur saute. Fixer la largeur : `w-24 whitespace-nowrap text-center`.
3. **`getCircuitColor(c)`** nécessite `currentData.subCircuits` → ne pas l'appeler dans des listeners qui peuvent tirer avant `processData()`.
4. **API Tempo** renvoie un `libCouleur` qui peut être `"BLEU"`, `"blanc"`, etc. → toujours `.toLowerCase()` avant d'indexer `TEMPO_TARIFS`.
5. **`Promise.allSettled`** pour les fetchs Tempo : une date ratée ne doit pas casser tout le reste. Fallback silencieux à `'bleu'`.
6. **Clé localStorage** : `emporia_selected_circuits`. La bumper si on change le format sérialisé.
7. **Éviter les calculs dans le `formatter` du tooltip** si possible — il est appelé à chaque pixel de mouvement de souris. Pré-calculer ce qui peut l'être.
8. **`dispatchAction({ type:'dataZoom', ... })`** déclenche l'event `datazoom` → qui déclenche `updateStats` → qui déclenche `renderPie` → boucle si mal gérée. `updateStats` ne doit pas dispatchAction.

---

## 🧪 Workflow de développement

1. Éditer `dashboard.html` directement (Edit tool, pas Write).
2. Rafraîchir le navigateur (F5) — pas de build, pas de watch.
3. Charger un des CSV d'exemple (`309064-Beauvallon-1MIN.csv`).
4. Optionnellement charger un CSV solaire pour tester les modes solaire.
5. Tester les scénarios dans `readme.md` section Vérification.

### Ordre de test recommandé après changements majeurs
1. Charger CSV → KPIs affichés, courbes rendues, couleurs cohérentes pill ↔ courbe.
2. Tester filtres (Tous/Aucun/pill individuelle, recherche).
3. Tester zoom (12h, 24h, 48h, 7j, Tout) + panning flèches clavier.
4. Tester J-1 + touche Espace (cycle Les deux ↔ Actuel ↔ J-1).
5. Basculer camembert/barres, empilé/individuel, %.
6. Activer simulation : sélectionner un circuit, bouger le slider, vérifier table détaillée.
7. Charger un CSV solaire → vérifier la ligne "☀ Couvert par solaire" dans la sim.
8. Toggle Tempo → vérifier disparition des bandes HC/HP et des cartes.
9. Refresh → sélection restaurée depuis localStorage.

---

## 📝 Règles pour toute nouvelle fonctionnalité

1. **Un seul fichier** : tout reste dans `dashboard.html`. Pas de split, pas de modules.
2. **Pas de dépendance npm** : si besoin d'une lib, l'ajouter en CDN dans le `<head>`.
3. **Mobile-friendly** : tester en viewport < 768px. Les graphiques doivent rester lisibles.
4. **Dark mode only** : pas de thème clair, assumé partout.
5. **Toujours passer par la zone visible** pour les calculs "stats" — ne jamais recalculer sur le CSV entier si l'utilisateur a zoomé.
6. **Persistance** : si un nouveau toggle doit survivre au refresh, utiliser `localStorage` avec préfixe `emporia_`.
7. **Accessibilité clavier** : tout nouveau contrôle interactif doit être atteignable au clavier.
8. **Documenter les raccourcis** dans l'overlay `?`.

---

## 🔗 API externes

### API Tempo (EDF)
- URL : `https://www.api-couleur-tempo.fr/api/jourTempo/{YYYY-MM-DD}`
- Pas d'auth, CORS ouvert, rate-limit large.
- Retourne `{ dateJour, codeJour, periode, libCouleur }` avec `libCouleur ∈ {bleu, blanc, rouge}`.
- Fallback silencieux à `'bleu'` si le fetch échoue.

### Tarifs Tempo (figés dans le code, ligne ~567)
```
bleu   : HC 0.1296 €  HP 0.1609 €
blanc  : HC 0.1486 €  HP 0.1894 €
rouge  : HC 0.1568 €  HP 0.7562 €
```
> Ces tarifs changent périodiquement. Prévoir une UI éditable (cf. `plan.md`).

Plage HC : `[00:00-06:00[ ∪ [22:00-24:00[` (France, abonnement EDF Tempo standard).
