# JPO-Molecule : la chimie en réalité virtuelle

Un TP de chimie à vivre dans un casque **Meta Quest 3**, ou directement dans un navigateur sur PC. On attrape des atomes, on construit des molécules aux vrais angles, on observe des orbitales et on casse des liaisons, à travers **10 jeux**.

Projet du département Mesures Physiques et de FEMTO-ST.

### ▶️ [Lancer l'application](https://fpalmino-lab.github.io/JPO-Molecule/)

![La salle virtuelle : les bacs d'atomes sur la table et le pupitre de choix des jeux](images/accueil.jpg)

## Sommaire

- [Démarrer](#démarrer)
- [Les 10 jeux](#les-10-jeux)
- [Commandes](#commandes)
- [Lancer le projet en local](#lancer-le-projet-en-local)
- [Organisation du code](#organisation-du-code)
- [Modifier le contenu](#modifier-le-contenu)

## Démarrer

**Avec un casque Quest 3**

1. Ouvrir le navigateur du casque et aller sur <https://fpalmino-lab.github.io/JPO-Molecule/>.
2. Appuyer sur le bouton **VR** en bas de la page.
3. Viser un jeu au laser sur le pupitre « CHOISIR UN JEU », devant la table, puis appuyer sur la gâchette.

**Sur un PC**

Ouvrir la même adresse dans un navigateur récent. Le mode PC s'active tout seul et rappelle les commandes en bas à gauche de l'écran.

## Les 10 jeux

| N° | Jeu | Ce qu'on y fait | Notion abordée |
|:--:|---|---|---|
| 1 | **Construire** | Assembler 24 molécules, du dihydrogène à l'urée | Valence, liaisons multiples, angles |
| 2 | **Retrouver** | Repérer la bonne molécule dans un tas et la poser sur le podium | Lecture d'une structure en 3D |
| 3 | **Densité** | Classer titane, fer, plomb, uranium et or | Masse volumique |
| 4 | **Explorer** | Choisir un élément dans le tableau périodique | Configuration électronique, orbitales, règle de Hund |
| 5 | **QCM** | Répondre à 10 questions tirées parmi 43 | Réseaux cristallins, molécules, culture générale |
| 6 | **Liaisons** | Partager des électrons pour former une molécule | Liaisons σ et π, orbitale σ*, polarité |
| 7 | **Formes** | Compter liaisons et doublets, puis les voir se repousser | Modèle VSEPR (AXₙEₘ) |
| 8 | **Liaisons H** | Approcher deux molécules, puis chauffer ou refroidir | Liaison hydrogène, états de la matière |
| 9 | **Réaction** | Casser les réactifs et former les produits | Conservation des atomes, bilan d'énergie |
| 10 | **Chiralité** | Tenter de superposer une molécule et son image miroir | Énantiomères |

### 1. Construire

Cinq bacs fournissent du carbone, de l'hydrogène, de l'oxygène, de l'azote et du soufre. Quand on approche un atome d'un autre, un fantôme montre où il va s'accrocher. Au relâchement, la liaison se forme avec les angles réels, et le nom de la molécule s'affiche. Une liaison peut devenir simple, double ou triple.

![Jeu 1 : la liste des molécules à construire et les bacs d'atomes](images/jeu-01-construire.jpg)

### 2. Retrouver

Une molécule est demandée par son nom. Il faut la reconnaître parmi d'autres, en les prenant en main pour les observer.

![Jeu 2 : plusieurs molécules en 3D sur la table](images/jeu-02-retrouver.jpg)

### 3. Densité

Cinq cubes de même taille sont à ranger du moins dense au plus dense, puis on vise **VALIDER**.

![Jeu 3 : cinq cubes de métal et leurs emplacements](images/jeu-03-densite.jpg)

### 4. Explorer

Chaque élément du tableau périodique affiche sa fiche, sa structure électronique et ses orbitales de valence en 3D. Les deux couleurs représentent les deux signes de la fonction d'onde. Une orbitale pleine est opaque, à moitié remplie elle est transparente, et vide elle est en fil de fer.

![Jeu 4 : le tableau périodique interactif](images/jeu-04-explorer.jpg)

### 5. QCM

Certaines questions se résolvent en observant un objet 3D posé sur la table : maille cristalline, molécule ou orbitale. Chaque réponse est suivie d'une explication.

![Jeu 5 : une question et ses quatre réponses](images/jeu-05-qcm.jpg)

### 6. Liaisons

L'atome central montre ses électrons célibataires et ses doublets. On lui apporte des atomes pour former les liaisons. H₂ et He₂ s'accompagnent d'un diagramme d'énergie, qui montre pourquoi He₂ n'existe pas. À la fin apparaissent les charges partielles et le moment dipolaire.

![Jeu 6 : l'atome d'oxygène et ses domaines électroniques](images/jeu-06-liaisons.jpg)

### 7. Formes

Pourquoi l'eau est-elle coudée ? On compte les liaisons (X) et les doublets non liants (E), on choisit la formule, puis les domaines s'écartent jusqu'à la forme réelle.

![Jeu 7 : la molécule d'eau et ses doublets non liants](images/jeu-07-formes.jpg)

### 8. Liaisons H

On forme une liaison hydrogène entre deux molécules d'eau, puis on constate que le méthane n'en forme pas. En chauffant les deux côte à côte, on comprend pourquoi l'eau bout à 100 °C et le méthane à −161 °C.

![Jeu 8 : deux molécules d'eau avec leurs charges partielles](images/jeu-08-liaisons-h.jpg)

### 9. Réaction

Trois réactions sont proposées :

- CH₄ + 2 O₂ → CO₂ + 2 H₂O
- 2 H₂ + O₂ → 2 H₂O
- N₂ + 3 H₂ → 2 NH₃

Un tableau compare l'énergie fournie pour casser les liaisons et l'énergie libérée en les formant.

![Jeu 9 : la combustion du méthane et son bilan d'énergie](images/jeu-09-reaction.jpg)

### 10. Chiralité

CHFClBr porte quatre groupes différents et ne se superpose pas à son image : la molécule est chirale. CH₂FCl, avec ses deux hydrogènes, s'y superpose.

![Jeu 10 : une molécule et son image dans un miroir](images/jeu-10-chiralite.jpg)

## Commandes

| Action | Quest 3 | PC |
|---|---|---|
| Choisir, prendre et poser | Gâchette, à la main ou au laser | Clic gauche (maintenu pour tenir) |
| Saisir toute la molécule | Grip | Clic droit |
| Changer une liaison (jeu 1) | Viser la liaison + gâchette ou A/X | Viser la liaison + E |
| Recommencer | B/Y maintenu 1,5 s | R maintenu 1,5 s |
| Tourner l'objet tenu | Tourner le poignet | Maj + souris |
| Approcher ou éloigner l'objet tenu | Bouger la main | Molette |
| Se déplacer | Joystick gauche | Z Q S D (W A S D en QWERTY) |
| Regarder autour de soi | Tourner la tête, ou joystick droit | Flèches, ou clic molette + glisser |
| Monter ou descendre | Joystick droit | |

Viser à nouveau le bouton du jeu en cours le relance aussi.

## Lancer le projet en local

Il n'y a rien à installer ni à compiler, mais il faut un petit serveur web : ouvrir `index.html` par un double-clic peut empêcher le chargement des polices.

```bash
git clone https://github.com/fpalmino-lab/JPO-Molecule.git
cd JPO-Molecule
python3 -m http.server 8000
```

Ouvrir ensuite <http://localhost:8000>. Une connexion Internet est nécessaire, car A-Frame est chargé depuis un CDN.

Pour tester dans le casque, passer par la version en ligne : le mode VR exige une adresse en HTTPS.

## Organisation du code

```text
index.html    Toute l'application : scène A-Frame et code JavaScript
fonts/        Police Roboto (MSDF) utilisée pour les textes en 3D
images/       Captures d'écran de ce README
```

Le projet utilise [A-Frame](https://aframe.io) 1.8.0, qui s'appuie sur three.js et WebXR. Dans `index.html`, les blocs principaux sont :

| Bloc | Rôle |
|---|---|
| `MOL` | Moteur moléculaire : liaisons et géométrie VSEPR |
| `MOLINFO` | Liste des molécules, formules et noms |
| `GAME2` à `GAME10` | Un bloc par jeu ; `GAME2` gère aussi le changement de jeu |
| `PCMODE` | Souris et clavier, hors VR |

Pour rester compatible avec le Quest 3, le code suit quatre règles, rappelées en tête du script :

1. Ne pas créer d'entités A-Frame dynamiquement : elles sont toutes déclarées à l'avance.
2. Ne pas mettre de `tick()` sur les entités `laser-controls`.
3. Lire l'état des boutons à chaque image au lieu d'utiliser des événements.
4. Obtenir la session VR avec `renderer.xr.getSession()`.

## Modifier le contenu

**Ajouter une question au QCM** : compléter le tableau `QCM_QUESTIONS`. La première réponse est la bonne, l'ordre est mélangé à l'affichage.

```js
{ q: 'Quel est le symbole chimique du fer ?',
  r: ['Fe', 'F', 'Fr', 'Fi'],
  e: 'Fe vient du latin ferrum.' }
```

Le champ facultatif `o` ajoute un objet 3D à observer, par exemple `o: { t: 'mol', n: 'Eau' }`.

**Changer les métaux du jeu 3** : modifier le tableau `METAUX`, en gardant cinq métaux rangés par densité croissante.

<br>

<sub>Palmino F. · IUT NFC Dpt Mesures Physiques</sub>
