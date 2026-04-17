# plan.md — Roadmap du Dashboard Emporia

> Feuille de route vivante : ce qui existe, ce qui est proposé, ce qui est idéé.
> À tenir à jour à chaque release de fonctionnalité.

---

## ✅ Fonctionnalités livrées

### Fondations
- [x] Upload CSV drag & drop + parsing PapaParse streaming
- [x] Overlay de chargement avec spinner
- [x] Nettoyage des headers (suffixes `(kWatts)`)
- [x] Séparation `mains` / `subCircuits`
- [x] Palette de 19 couleurs cohérente pill ↔ courbe ↔ pie ↔ table
- [x] Formatage intelligent des timestamps (HH:mm / DD/MM HH:mm / DD MMM)

### KPIs
- [x] Consommation Totale (kWh), Puissance Max, Puissance Moyenne
- [x] Phase Dominante (circuit top)
- [x] Coût Estimé avec prix éditable inline (défaut 0,25 €/kWh)
- [x] Recalcul automatique sur `datazoom` (zone visible uniquement)

### Timeline
- [x] Mode Empilé / Individuel (individuel par défaut)
- [x] Mode normalisé (%) avec axe Y bloqué à 100
- [x] Comparaison J-1 avec série pointillée en opacité réduite
- [x] Touche Espace pour cycler : Les deux ↔ Actuel ↔ J-1 seul
- [x] Stats recalculées sur J-1 quand le mode "J-1 seul" est actif
- [x] Badge en coin haut-droit : kWh total + coût estimé
- [x] Tooltip ECharts invisible + panel custom flottant à droite
- [x] Tri par valeur décroissante dans le tooltip, surbrillance au curseur Y
- [x] Affichage du delta (valeur J-1 vs courante) dans le tooltip

### Navigation
- [x] Boutons de zoom rapide : 12h, 24h assisté (minuit→minuit), 48h, 7j, Tout
- [x] Panning clavier : ←/→ (10%), Shift+←/→ (100%)
- [x] Zoom clavier : ↑/↓
- [x] Enter : isoler la courbe survolée
- [x] `?` : overlay d'aide clavier

### Filtres & Comparaison
- [x] Pills cliquables avec pastille de couleur
- [x] Recherche texte temps réel
- [x] Boutons Tous / Aucun
- [x] Persistance `localStorage` (clé `emporia_selected_circuits`)
- [x] Tableau triable : Circuit / Min / Moy / Max / Total / % / Coût
- [x] Barre de progression visuelle proportionnelle par ligne

### Répartition
- [x] Toggle Camembert ↔ Barres horizontales
- [x] Synchronisation zone visible

### Tempo (EDF)
- [x] Récupération automatique des couleurs de jour via API publique
- [x] Bandes HC/HP colorées par couleur de jour sur le timeline (via ghost series)
- [x] Gestion correcte de la frontière 06:00 (jour Tempo ≠ jour calendaire)
- [x] Détail par couleur de jour : kWh + coût HC/HP
- [x] Toggle pour désactiver Tempo (retombe sur prix simple)
- [x] Coût Tempo pris en compte dans KPI + tableau + badge

### Simulation de décalage
- [x] Panel dédié avec sélecteur d'appareil + slider ±12h
- [x] Rendu fluide via partial `setOption` (séries avec IDs stables)
- [x] Flag `simSeriesActive` pour première création des séries
- [x] Tableau détaillé par tranche tarifaire (6 slots : bleu/blanc/rouge × HC/HP)
- [x] Prise en compte solaire (ligne "☀ Couvert par solaire")
- [x] Calcul net grid = `max(0, consommation - solaire)`
- [x] Calcul limité à la zone visible (cohérent avec le reste)

### Solaire
- [x] Upload CSV solaire séparé (auto-détection colonnes)
- [x] Détection automatique W vs kW (facteur 0.001 si valeurs > 100)
- [x] Agrégation par buckets minute
- [x] KPI : Autoconsommation, Surplus, Taux de couverture
- [x] Série solaire en ligne pointillée sur le timeline

### Phases principales
- [x] Graphique dédié A/B/C avec couleurs conventionnelles

### Expérience
- [x] Mode plein écran par graphique (API Fullscreen native)
- [x] Export CSV par appareil sur zone visible
- [x] Icônes Lucide

---

## 🟨 En cours / à affiner

- [ ] **Documentation développeur à jour** (`CLAUDE.md` existe, le maintenir)
- [ ] **Tests manuels systématiques** après chaque merge significatif (checklist `readme.md` §Vérification)
- [ ] **Responsive mobile** : vérifier les bandes Tempo et la hauteur des graphes < 768px

---

## 🎯 Phase 4 — Tempo avancé (priorité haute)

### 4A. Tarifs Tempo éditables
Les tarifs changent périodiquement (EDF met à jour 1-2 fois/an).
- UI compacte avec les 6 champs (bleu/blanc/rouge × HC/HP)
- Persistance `localStorage` (`emporia_tempo_tarifs`)
- Bouton "Réinitialiser aux valeurs EDF"
- Éditeur accessible depuis la carte Coût
- **Zone** : nouveau overlay + modification `TEMPO_TARIFS` en `let` + hooks dans `processData`

### 4B. Alerte jours rouges
- Banner rouge en haut si le fichier couvre un ou plusieurs jours rouges
- Liste des dates concernées avec consommation HP atteinte
- Lien clic → zoom sur la plage concernée
- **Zone** : bandeau sous le header, fonction `checkRedDaysAlert()`

### 4C. Meilleur créneau pour un appareil
"Si je décale la conso de X, quel est le meilleur moment ?"
- Sélecteur d'appareil (même que simulation)
- Brute force : tester tous les décalages de -24h à +24h par pas de 15 min
- Scorer par coût net (incluant solaire si dispo)
- Afficher le top 3 créneaux + gain €
- Bouton "Appliquer ce décalage" qui configure la simulation
- **Zone** : nouveau bouton dans le panel simulation + fonction `findBestShiftWindow(circuit)`

### 4D. Historique des économies
- Au fil des sessions, sauvegarder les simulations validées
- Cumul des gains potentiels sur toute la période chargée
- Export CSV du plan de décalages
- **Zone** : clé `emporia_savings_log`, nouveau panel "Historique"

---

## 🎯 Phase 5 — Analyses poussées (priorité moyenne)

### 5A. Profils horaires moyens
- Calcul de la consommation moyenne par heure (0-23h) sur toute la période
- Graphique 24h typique par appareil
- Utile pour repérer les habitudes à optimiser

### 5B. Détection d'anomalies
- Marquer les pics > N × médiane (N réglable)
- Marquer les périodes de conso inhabituellement basse (absence/panne)
- Annotations visuelles sur le timeline

### 5C. Corrélations inter-appareils
- Matrice de corrélation Pearson entre circuits
- Identifier les appareils qui "démarrent ensemble"
- Tableau cliquable : sélectionner 2 circuits → timeline dédié

### 5D. Comparaison multi-périodes
- Superposer semaine N vs semaine N-1 vs semaine N-52
- Mode "empreinte hebdo" (heatmap 7 jours × 24h)

### 5E. Export PDF du dashboard
- Bouton "Rapport PDF" qui capture timeline + pie + table + KPIs
- Utiliser `html2canvas` + `jsPDF` via CDN

---

## 🎯 Phase 6 — Polish & UX (priorité basse)

### 6A. Thèmes
- Thème clair optionnel (actuellement dark only)
- Toggle depuis le header, persisté

### 6B. Annotations utilisateur
- Clic-droit sur le timeline → ajouter une note à un instant
- Persistée en localStorage, affichée comme markLine
- Cas d'usage : "Installation nouveau frigo", "Vacances", etc.

### 6C. Objectifs de consommation
- Définir un objectif kWh/mois par appareil
- Jauge sur la carte circuit dans la table
- Alerte si dépassement projeté

### 6D. Import multi-fichiers
- Charger plusieurs CSV et les fusionner (concaténation temporelle)
- Permet d'analyser une année complète en une vue

### 6E. Drag-to-zoom amélioré
- Raccourci "double-clic" pour zoomer à la journée cliquée
- Shift + drag : sélection de plage explicite

### 6F. Minimap de navigation
- Barre fine sous le dataZoom qui montre la silhouette totale de la conso
- Clic = saut direct

---

## 🚀 Stretch / idées exploratoires

- **PWA offline** : service worker, installable en app
- **API météo** : corréler la conso chauffage/clim avec température extérieure
- **Prédictions** : régression simple pour estimer la facture fin de mois
- **Mode ménage** : comparer plusieurs profils familiaux anonymisés (opt-in)
- **Intégration domotique** : export JSON vers Home Assistant / Domoticz
- **Commande vocale** : "montre-moi le coût de la semaine dernière"

---

## 🐛 Bugs connus / dette technique

- [ ] `renderTimeline` est longue (>300 lignes) — extraire la construction des séries dans un helper `buildSeries()`
- [ ] `updateStats` mélange plusieurs responsabilités (KPIs + Tempo + sim + table) — scinder en `computeBaseStats`, `computeTempoStats`, `computeSimDetail`
- [ ] `getSolarValueAt` fait un lookup O(1) par minute mais le bucket est calculé dans chaque appel de boucle → pré-indexer si perf problématique sur 1SEC
- [ ] Le panel flottant `hover-panel` peut déborder verticalement si beaucoup d'appareils sélectionnés → prévoir scroll interne
- [ ] Les bandes Tempo sont reconstruites à chaque `renderTimeline` → memoizer sur `timeLabels` + `tempoDayColors`
- [ ] Aucune gestion d'erreur explicite si le CSV a un format inattendu (colonnes absentes) → afficher un toast
- [ ] `computeOffsetPoints` assume que l'intervalle est constant sur tout le fichier → fragile sur CSV agrégés mixtes

---

## 📋 Checklist nouvelle feature

Avant de merger, vérifier :

- [ ] Lu `CLAUDE.md` et respecté les conventions
- [ ] Zoom préservé après l'action ?
- [ ] Compatible mobile (< 768px lisible) ?
- [ ] Raccourci clavier documenté dans l'overlay `?` si applicable ?
- [ ] `lucide.createIcons()` appelé après injection HTML avec icônes ?
- [ ] `persistSelection()` ou équivalent localStorage si état à conserver ?
- [ ] Testé en mode J-1 / simulation / solaire (trois modes souvent cassés par les refactors) ?
- [ ] Testé avec CSV 1SEC (volumes) + CSV 1H (agrégé) — `consFactor` correct ?
- [ ] Pas de régression sur le tableau de comparaison ni sur le panel hover ?
- [ ] Section "livrées" de `plan.md` mise à jour ?
