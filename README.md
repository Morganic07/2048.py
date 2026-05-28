# 2048 



**Clickez ICI : https://Morganic07.github.io/2048.py/**

---

## Commandes

Le but est de faire glisser des tuiles sur une grille de 4x4 pour les combiner et créer une tuile portant le nombre **2048**. Vous pouvez continuer à jouer au-delà pour maximiser votre score.

* **Déplacements :** * Touches **`Z`**, **`Q`**, **`S`**, **`D`** 
  * Touches **`I`**, **`J`**, **`K`**, **`L`** (Alternative)
  * **Flèches directionnelles** (Alternative)
* **Rembobiner (Annuler le dernier coup) :** Touche **`B`** 

---

## Architecture


### Python
* `constants.py` : Centralise la charte graphique 
* `logic.py` : Contient le cœur algorithmique indépendant de l'interface (matrices, transpositions, inversions et calculs de fusions).
* `run2048.py` : Gère l'interface graphique utilisateur (GUI) via la bibliothèque *Tkinter* 

### HTML / CSS/ JS
* `index.html` : Fusion stratégique des trois fichiers Python en une interface web fluide. Les fonctions matricielles de `logic.py` ont été réécrites en Vanilla JavaScript et l'interface utilise le DOM HTML5 pour un rendu moderne et adaptatif.

