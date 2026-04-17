# Emporia Energy Dashboard - Documentation (Mise à jour)

Ce document décrit l'ensemble des fonctionnalités et de l'architecture du projet de tableau de bord pour l'analyse des données de consommation électrique Emporia.
Il a été conçu pour qu'un prochain LLM puisse reprendre le projet et comprendre immédiatement les choix techniques et l'état actuel de l'application.

## 🎯 Objectif du Projet
Créer un tableau de bord (« Dashboard ») interactif autonome ("Client-Side Only") capable de visualiser et d'analyser des exports CSV volumineux de l'application Emporia Energy (1MIN, 15MIN, 1H, 1DAY) sans nécessiter de serveur backend ni d'installation (Python/Node.js). Tout s'exécute dans le navigateur de l'utilisateur.

## 🛠 L'Architecture & Technologies Utilisées
L'application est entièrement contenue dans un seul fichier : `dashboard.html`.
- **HTML5 / JavaScript (Vanilla)** : Logique métier en JS natif pour des performances optimales avec les grands tableaux de données.
- **Tailwind CSS (via CDN)** : Utilisé pour styliser l'UI (Dark Mode, effets Glassmorphism, composants Responsive).
- **Apache ECharts (via CDN)** : Moteur de rendu très performant (Canvas) pour générer les graphiques temporels (Timeline), circulaires (Pie) et linéaires (Phases).
- **PapaParse (via CDN)** : Librairie de référence pour lire et parser récursivement de lourds fichiers CSV directement depuis la RAM du navigateur.
- **Lucide Icons (via CDN)** : Icônes vectorielles légères pour l'interface.

## 🚀 Fonctionnalités Actuelles (Implémentées)

### 1. Chargement des données local (Drag & Drop)
- Possibilité de glisser-déposer le fichier CSV. Le traitement et le nettoyage des entêtes (suppression des suffixes `(kWatts)`) se font instantanément.
- Séparation automatique des phases principales (`Mains`) et des sous-circuits (`subCircuits`).
- **Indicateur de chargement** : Un overlay avec spinner s'affiche pendant le parsing PapaParse, puis se masque automatiquement à la fin.

### 2. Indicateurs de Performances (KPIs) Dynamiques
- L'interface calcule en temps réel :
  - **Consommation Totale (kWh)**
  - **Puissance Max atteinte (kW)**
  - **Puissance Moyenne (kW)**
  - **Coût Estimé (€)** avec un champ de saisie inline pour le prix au kWh (défaut : 0,25 €/kWh)
  - **Phase Dominante** (circuit le plus consommateur sur la plage visible)
- **Synchronisation au Zoom** : Ces indicateurs ne reflètent **que** la partie temporelle actuellement visible sur le graphique. Le recalcul (via `updateStats()`) est déclenché par l'événement `datazoom` de ECharts.

### 3. Graphique Temporel Principal (Timeline)
- Plot de toutes les séries temporelles sélectionnées.
- **Palette de couleurs explicite** : 19 couleurs distinctes définies dans la constante `PALETTE` et appliquées de façon cohérente sur tous les graphiques (timeline, camembert, phases) et sur les pilules de filtre.
- **Formatage intelligent des timestamps** : L'axe X affiche HH:mm pour les données intraday (≤ 2 jours), DD/MM HH:mm pour le multi-jours (≤ 30 jours), et DD MMM au-delà. Géré par la fonction `formatDateTime()`.
- **Mode Individuel par défaut** : Pour pouvoir comparer les courbes de deux appareils sans la distorsion d'un graphique empilé (les courbes partent toujours de `y = 0`).
- **Bouton Empilé / Individuel** : Bascule la propriété `stack` de ECharts.
- **Vue normalisée (%)** : Bouton `%` qui transforme chaque point en proportion du total instantané (force le mode empilé). L'axe Y passe à max 100.
- **Interactions Avancées au Survol** :
  - La courbe la plus proche du curseur est automatiquement calculée selon la coordonnée Y (`timelineChart.getZr().on('mousemove')`) pour une réactivité instantanée.
  - La bulle d'information affiche le circuit en surbrillance, trie les appareils par valeur décroissante, et indique le % du total pour chaque appareil.
  - **Panel d'information flottant** : Le contenu du tooltip est rendu dans un `<div id="hover-panel">` en `position: fixed` sur le bord droit de l'écran, complètement en dehors des graphiques pour ne pas masquer les courbes. Le tooltip ECharts interne est rendu invisible (`opacity:0; width:1px`), seul le panel custom est visible. Il disparaît au `mouseout`.
- **Comparaison J-1 / S-1** : Bouton `J-1` qui cycle entre les états Off → J-1 (décalage 24h) → S-1 (décalage 7j) → Off. Ajoute une série en pointillés et opacité réduite pour chaque circuit sélectionné. Le tooltip affiche le delta (`+/-`) entre la valeur courante et la valeur de référence. Le nombre de points de décalage est calculé par `computeOffsetPoints()` depuis l'intervalle du CSV.
- **Navigation au Clavier** (active au survol du graphique) :
  - `Flèches Gauche / Droite` : Faire défiler (panner) le graphique de 10%.
  - `Shift + Flèches Gauche / Droite` : Faire défiler de 100% de la vue actuelle (idéal pour balayer jour par jour).
  - `Flèches Haut / Bas` : Zoomer / Dézoomer de la période temporelle observée.
  - `Touche Entrée` : Isole la courbe actuellement en surbrillance (désélectionne toutes les autres d'un coup).
  - `?` (hors graphique) : Ouvre/ferme l'overlay d'aide clavier.

### 4. Boutons de Zoom Temporels
- **12h, 24h, 48h, 7j** : Centrés sur la vue courante, ils recadrent la fenêtre temporelle sur la durée choisie. Implémentés via `zoomToHours(hours)`.
- **24h (assisté)** : Aligne la vue exactement sur la journée courante (minuit → minuit), via `zoomTo24h()`.
- **Tout** : Rétablit le zoom à 100% du fichier (`resetZoom()`).

### 5. Filtrage Avancé des Appareils
- Pilules cliquables pour chaque circuit, avec un point de couleur correspondant à la courbe du graphique.
- **Champ de recherche** : Filtre les pilules par nom en temps réel (`filterPills(query)`).
- Boutons rapides `Tous` / `Aucun`.
- **Persistance localStorage** : La sélection courante est sauvegardée dans `localStorage` (clé `emporia_selected_circuits`) et restaurée au chargement du fichier suivant.
- La modification d'un filtre met à jour les courbes, les KPIs, le graphique de répartition et le tableau de comparaison.

### 6. Graphique de Répartition par Circuit
- **Toggle Camembert / Barres horizontales** : Les barres permettent une comparaison de magnitude bien plus précise que le camembert. Le même conteneur ECharts et les mêmes données sont réutilisés ; l'état est géré par le booléen `isPieMode`.
- Le camembert affiche les labels uniquement au survol (emphase), sans labels statiques qui se superposent. Le tooltip affiche le nom complet et le pourcentage.
- **Synchronisation Dynamique** : Se reconstruit sur `getVisibleDataSlice()` pour ne refléter que la plage temporelle visible.

### 7. Tableau de Comparaison des Circuits
- Tableau HTML trié et cliquable, affiché sous les graphiques principaux.
- **Colonnes** : Circuit (avec point de couleur), Min (kW), Moy (kW), Max (kW), Total (kWh), % du Total, barre visuelle proportionnelle.
- **Tri** : Clic sur n'importe quel en-tête pour trier asc/desc. État géré dans `tableSortState`. Par défaut trié par Total décroissant.
- Se rafraîchit automatiquement à chaque changement de zoom ou de filtre (appelé depuis `updateStats()`).

### 8. Visualisation des Phases Principales (Mains)
- Un graphique différencié en bas de l'écran trace le courant des compteurs généraux A, B, et C.
- Couleurs fixes conventionnelles : A = rouge (`#ef4444`), B = bleu (`#3b82f6`), C = vert (`#22c55e`), définies dans la constante `PHASE_COLORS`.

### 9. Mode Plein Écran
- Chaque graphique (timeline, répartition, phases) possède un bouton expand qui appelle l'API native `requestFullscreen()` sur son conteneur wrapper.
- L'événement `fullscreenchange` déclenche `resize()` sur l'instance ECharts correspondante pour s'adapter à la taille.

### 10. Aide Clavier
- Bouton `?` dans le header et touche `?` (hors survol de graphique) ouvrent un overlay modal listant tous les raccourcis clavier disponibles.

### 11. Outil d'Exportation CSV Avancé
- Un bouton `CSV` dans l'en-tête du graphique temporel.
- Génère **un fichier CSV indépendant pour chaque appareil** coché, sur la plage temporelle visible uniquement.
- Le nom du fichier de sortie est construit proprement selon le nom du circuit.

## 🧠 Notes Techniques pour le prochain Agent (LLM)

### Architecture de l'état global
- `currentData` (`{ data, headers, circuits, subCircuits, mains, timeLabels }`) : données brutes du CSV, ne pas modifier après `processData()`.
- `selectedCircuits` : `Set` JS des circuits cochés. Persisté dans localStorage.
- `isStacked`, `isNormalized`, `isPieMode`, `comparisonOffset` : état des toggles d'affichage.
- `tableSortState` (`{col, asc}`) : état de tri du tableau.
- `hoveredSeriesName`, `currentMouseYValue` : état du survol souris pour la surbrillance.

### Fonctions clés
- `getVisibleDataSlice()` : retourne le slice du dataset correspondant à la fenêtre de zoom courante. À appeler pour tout calcul "sur la vue visible".
- `getCircuitDisplayName(c)` : nom court pour l'affichage UI (ex: "cuisine/four").
- `getCircuitLegendName(c)` : nom utilisé comme clé dans `legend.selected` d'ECharts (ex: "Kitchen-cuisine/four"). Cohérent avec les clés des séries.
- `getCircuitColor(c)` : couleur de la palette pour un circuit donné.
- `computeOffsetPoints(days)` : calcule le nombre de points de données correspondant à N jours d'écart, en lisant l'intervalle entre les deux premiers timestamps.
- `buildTooltipHTML` est intégré dans le `formatter` du tooltip — si tu veux le réutiliser, extrais-le en fonction autonome.
- `formatDateTime(value)` / `formatDateTimeFull(value)` : formatent un timestamp ISO en texte lisible selon la plage totale du fichier.

### Panel tooltip custom
Le tooltip ECharts du graphique principal est rendu **invisible** (via `extraCssText: 'opacity:0;width:1px;...'`) mais reste fonctionnel : son `formatter` est appelé normalement à chaque mouvement de souris. Le contenu HTML généré est dupliqué dans `<div id="hover-panel">` positionné en `position: fixed; right: 20px` en dehors du DOM des graphiques. Ce panel est masqué au `mouseout` du canvas ECharts.

### Identifiants des circuits
- `c.replace(/Beauvallon-/, '')` → clé legend ECharts (utilisée dans `legend.selected`).
- `.split('-').pop()` → nom court pour l'affichage (pilules, KPI). À n'utiliser que pour l'affichage, pas comme identifiant système.

### Calculs ECharts de Surbrillance
La mise en surbrillance custom s'appuie sur `convertFromPixel('grid', [x,y])` pour lire la valeur Y physique de la souris, car l'événement `mouseover` natif des séries ECharts n'est pas assez réactif (requiert de croiser exactement le pixel du trait). Toujours utiliser `timelineChart.getZr().on('mousemove')` pour les interactions souris custom.

### Injection d'icônes
Après toute insertion HTML dynamique contenant `data-lucide="..."`, appeler `lucide.createIcons()` pour que les icônes soient rendues.
