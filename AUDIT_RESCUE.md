# Rapport d'Audit & Rescue Mobile - PeakClimb

* **Membre(s) du groupe :Sullyvan Anridhoini
* **URL GitHub Pages :https://sullyvananridhoini.github.io/reponsiv_web_designSullyvanAnridhoini/

---

## 1. Enquête : Défauts cachés identifiés

| # | Fichier concerné | Symptôme observé (DevTools / Lighthouse / Mobile) | Cause racine dans le code | Correction appliquée |


styles.css | Zoom bloqué et page figée sur mobile. | Viewport mal configuré width=1024. | Adaptation automatique à la largeur de l'écran. |
styles.css | Bande blanche / scroll horizontal sur les petits écrans. | Tailles en pixels fixes. | Utilisation de largeurs fluides et flexibles. |
index.html | Image principale coupée en deux sur mobile. | Hauteur fixe 100vh bloquan. | Passage en hauteur minimale et affichage sur une colonne. |
styles.css | Boutons trop petits et durs à cliquer au doigt. | Liens trop serrés et texte trop petit. | Agrandissement des boutons à 44px min et texte à 16px. |
tarifs.html | Horaires et tarifs cachés au premier regard. | Info visible uniquement au survol de la souris. | Suppression du survol obligatoire : tout est visible direct.
tarifs.html | Tableau des prix illisible sur smartphone. | Tableau trop large pour un écran de 375px. | Transformation des lignes en cartes empilées. |index.html | Clavier inadapté et zoom bizarre de l'iPhone. | Champs de texte standards et police trop petite. | Utilisation des bons types email,tel et police 16px.
assets/ | Site extrêmement lent à charger (images lourdes). | Photos non optimisée de 5,5 Mo. | Conversion en WebP léger et réservation d'espace.

## 2. Preuves mesurées (Lighthouse Mobile & Smartphone réel)

Scores Lighthouse Mobile AVANT :** Performance `70` / Accessibilité `89` / Bonnes Pratique `100`
Scores Lighthouse Mobile APRÈS (sur GitHub Pages) :** Performance `92` / Accessibilité `95` / Bonnes Pratiques `100` 
Test sur smartphone réel :** Testé sur iPhone (Safari / iOS 17) : affichage fluide, navigation au pouce confortable, absence totale de scroll horizontal et mode sombre 
fonctionnel selon l'OS.
---

## 3. Deux arbitrages techniques justifiés (2 à 4 lignes chacun)

### Arbitrage 1 - Ergonomie mobile (navigation, tableau des tarifs ou formulaire)
Pour le tableau des tarifs, nous avons choisi de basculer chaque ligne en cartes empilées sur mobile, 
plutôt que d'utiliser un simple conteneur scrollable horizontalement.
Cela évite aux utilisateurs de devoir scroller latéralement pour comparer les prix, rendant la lecture directe, naturelle et parfaitement lisible sur un écran de 375px.

### Arbitrage 2 - Performance ou CSS avancé (images/CLS, `@container`, mode sombre ou PWA)
Le passage des images au format WebP et l'ajout de dimensions fixe ont permis d'améliorer le chargement des pages et d'éviter les décalages d'affichage.
Grâce à @container, les cartes s'adaptent automatiquement à leur espace disponible, que ce soit dans la grille principale ou dans la sidebar,
sans avoir besoin de créer plusieurs versions du CSS.
