# TEL AVIV OS : ta NumWorks à Tel Aviv

**TEL AVIV OS remplace l'écran d'accueil de la calculatrice NumWorks (n0110,
n0115 ou n0120) par un bureau aux couleurs de Tel Aviv** : bleu et blanc
partout, la Ville blanche et ses immeubles Bauhaus, la promenade du bord de
mer, les palmiers, les mouettes, la Méditerranée et le matkot sur la plage.

![Aperçu de TEL AVIV OS](docs/apercu.png)

<p align="center"><img src="docs/bureau.gif" alt="Navigation dans le bureau de TEL AVIV OS" width="480"></p>

> Au démarrage, le soleil se lève sur la mer derrière les tours, deux bandes
> bleues traversent l'écran, l'étoile apparaît et la calculatrice te dit
> « Shalom ! ».

## Ce que fait TEL AVIV OS

### Le bureau (touche 1)

- **Une fenêtre blanche à barre de titre bleue**, avec une bande bleue en
  bas : le drapeau sert de cadre au bureau.
- **Chaque appli est une tuile** façon Ville blanche (Calculs, Grapheur,
  Équations, Stats, Probas, Suites, Régressions, Inférence, Finance,
  Python, Éléments, Réglages) ; la tuile choisie s'allume en bleu clair et
  sautille.
- **Tes jeux `.nwa`** sont sur la page 2, avec leur propre icône.
- **OK** : l'appli s'ouvre en zoom (« Yalla, on y va... »), puis démarre.
- **Des mouettes** traversent la barre de titre en battant des ailes.
- **La barre des tâches bleue** : l'étoile, le nom et la description de
  l'appli choisie, et 4 tuiles de lancement rapide (1 à 4).
- En haut : l'heure (une fois réglée) et la batterie.

### Les widgets (touche 2)

| Widget | |
| --- | --- |
| **Horloge** | horloge à aiguilles avec trotteuse, à l'heure de Tel Aviv. OK pour la régler (▲▼ les heures, ◀▶ les minutes), elle s'affiche ensuite en haut de l'écran. |
| **Météo** | la météo de Tel Aviv, presque toujours au soleil ; au-dessus de 32°, c'est le *hamsin*. OK : demain, après-demain. |
| **Mot hébreu** | un mot par jour, écrit en hébreu avec sa prononciation et sa traduction : Shalom, Toda, Boker tov, Laila tov, Yam, Hof, Shemesh, Yalla, Sababa, Mahshevon. OK : mot suivant. |
| **Matkot** | le jeu de raquettes des plages de Tel Aviv : renvoie la balle à ton partenaire le plus longtemps possible (◀ ▶ pour déplacer ta raquette). Elle accélère à chaque échange ; le record est gardé. |

![Les widgets](docs/widgets.png)

### La plage (touche 3)

La plage de Tel Aviv en animation : la mer et ses reflets, les vagues qui
viennent mourir sur le sable, un voilier, les mouettes, les tours au loin et
deux joueurs de matkot. **OK** passe du jour au coucher de soleil puis à la
nuit (les tours s'allument). **Au bout d'une minute sans toucher à rien, la
plage devient l'économiseur d'écran.**

<p align="center"><img src="docs/plage.gif" alt="La plage de TEL AVIV OS" width="480"></p>

### Les fonds d'écran (touche 4)

◀ ▶ pour choisir, OK pour appliquer : **Tayelet** (la promenade, la mer, les
palmiers et le stand de falafels), **Ville blanche** (les immeubles Bauhaus
et leurs longs balcons) ou **Jaffa la nuit** (le vieux port, son phare et
les lumières de la ville sur l'eau).

### Toute la calculatrice en bleu

La barre de titre des applis, les sélections, les curseurs et les boutons
passent au bleu du drapeau.

## Images

| | | |
| --- | --- | --- |
| ![Démarrage](docs/demarrage.png) | ![Bureau](docs/accueil.png) | ![Sélection](docs/selection.png) |
| ![Jeux](docs/jeux.png) | ![Ouverture d'une appli](docs/ouverture.png) | ![Widgets](docs/widgets.png) |
| ![Matkot](docs/matkot.png) | ![Fin de partie](docs/matkot_fin.png) | ![Mot hébreu](docs/widgets_mot.png) |
| ![La plage](docs/plage.png) | ![Coucher de soleil](docs/plage_coucher.png) | ![La nuit](docs/plage_nuit.png) |
| ![Choix du fond](docs/fonds_ville.png) | ![Fond Ville blanche](docs/bureau_ville.png) | ![Fond Jaffa](docs/bureau_jaffa.png) |

## Touches

| Touche | Action |
| --- | --- |
| ◀ ▶ ▲ ▼ | se déplacer (▼ sur la dernière ligne : page suivante) |
| OK ou EXE | ouvrir l'appli, utiliser le widget, changer l'heure de la plage |
| 1, 2, 3, 4 | Applications, Widgets, Plage, Fonds d'écran |
| Retour | revenir au bureau (sur le bureau : première appli) |

## Installation

### 1. Obtenir TEL AVIV OS

Depuis juillet 2021, le code d'Epsilon (le logiciel de la NumWorks) n'est plus
sous licence libre. TEL AVIV OS ne publie donc **aucun code ni aucun firmware
de NumWorks** : seulement un **patch** (`patches/telaviv-os-epsilon.patch`) et
son propre code. Le firmware se compile à partir des sources officielles de
NumWorks, dans ton compte GitHub ou sur ton Mac.

**Sans rien compiler (Mac ou Windows)**

1. En haut de cette page : **Use this template** > **Create a new
   repository**, coche **Private** (obligatoire : la compilation refuse de
   tourner dans un dépôt public, pour que le firmware ne soit pas
   téléchargeable par tous).
2. Facultatif : ajoute tes jeux `.nwa` dans le dossier `games/` de ta copie
   privée (*Add file* > *Upload files*). Chaque jeu devient une tuile du
   bureau.
3. Dans ta copie : onglet **Actions** > **Build TELAVIV-OS** > **Run
   workflow**.
4. Environ 30 minutes plus tard (un firmware par modèle), en bas de la page
   de la compilation, télécharge **TELAVIV-OS-Mac** ou **TELAVIV-OS-Windows**
   et décompresse-le (deux fois pour la version Mac : GitHub met le zip dans
   un zip).

**En compilant sur ton Mac**

```bash
brew install make dfu-util libusb
brew install --cask gcc-arm-embedded
git clone https://github.com/derim00/telaviv-os.git && cd telaviv-os
./scripts/build-firmware.sh
```

Le script télécharge Epsilon au commit indiqué dans `EPSILON_COMMIT`,
applique le patch, compile, prépare les jeux de `games/` et remplit le
dossier `installer/`.

### 2. Installer sur la calculatrice

**Sur Mac**

1. Une seule fois : `brew install libusb dfu-util` (et
   `brew install --cask gcc-arm-embedded` pour ajouter d'autres jeux).
2. Double-clique sur **`Installer TELAVIV-OS.command`** (la première fois :
   clic droit > **Ouvrir**). La page de l'installateur s'ouvre
   (http://127.0.0.1:8783).

**Sur Windows** (rien à installer : ni Python, ni pilote)

1. Décompresse **TELAVIV-OS-Windows** (clic droit > *Extraire tout*).
2. Double-clique sur **`Installer TELAVIV-OS.exe`** (si SmartScreen
   s'affiche : *Informations complémentaires* > *Exécuter quand même*).
   Laisse la fenêtre noire ouverte, ferme-la à la fin pour quitter.

**Ensuite, sur les deux**

3. Branche la calculatrice en USB et appuie sur **Reset** au dos : elle
   redémarre sur le système officiel.
4. Quand le voyant passe au vert, glisse tes jeux `.nwa` dans la page si tu
   veux, puis clique sur **Installer TEL AVIV OS**.

Seul le **slot B** est écrit : le système officiel (slot A) n'est jamais
modifié.

## À savoir

- **Calculatrice** : NumWorks **n0110**, **n0115** ou **n0120**, logiciel
  officiel **26.4.1** dans le slot A. L'installateur choisit tout seul le
  firmware du modèle branché.
- **Un seul système dans le slot B** : TEL AVIV OS remplace AERO-OS, CRUSH,
  PS5-OS… (et inversement). Les installateurs peuvent tourner en même temps
  (TEL AVIV OS utilise le port 8783).
- **Heure** : la NumWorks n'a pas d'horloge interne ; l'heure se règle dans
  le widget Horloge et tourne tant que la calculatrice ne redémarre pas.
  Pareil pour le fond d'écran choisi et le record de matkot.
- **Mode examen** : les jeux sont refusés, et Python, Éléments ou Équations
  suivent les règles de l'examen comme d'habitude.
- **Accents et hébreu** : la police de la NumWorks n'a ni lettres accentuées
  ni lettres hébraïques ; les textes s'affichent sans accents et les mots en
  hébreu sont des images dessinées à l'avance.
- **Home et On/Off** : le correctif du plantage Home / On-Off de Windows-OS
  est repris. Home ramène toujours au bureau.
- **Jeux** : seulement des applis `.nwa` dont tu as le droit de te servir, et
  uniquement dans ta copie privée : jamais dans un dépôt public.

## Comment c'est fait

| Fichier (dans le patch) | Rôle |
| --- | --- |
| `apps/home/ds/shell.cpp` | tout le bureau : démarrage, fenêtre et tuiles, barre des tâches, widgets, matkot, plage animée, fonds d'écran, mouettes et animations |
| `apps/home/ds/gfx.cpp` | rendu par bandes en RAM (repris de mes autres systèmes), images avec transparence, texte, formes arrondies, traits antialiasés |
| `apps/home/ds/gen_icons.py` | dessine les tuiles des applis, l'étoile, les palmiers, les mouettes, le voilier, les raquettes, la météo et les mots en hébreu dans `ds_icons.h` |
| `apps/home/controller.cpp` | relie l'accueil à Escher et dessine les animations directement à l'écran |
| `escher/include/escher/palette.h`, `theme/light_theme.h` | le thème bleu de toute la calculatrice |
| `escher/src/run_loop.cpp` | animations : l'appli d'accueil peut demander une image toutes les 40 ms |
| `scripts/photos.py` | transforme la séance photo du simulateur (`DS_SHOTS=dossier`) en PNG et GIF |

## Licence

Le code de TEL AVIV OS est sous licence **CC BY-NC-SA 4.0** (voir `LICENSE`).
Epsilon reste la propriété de NumWorks et n'est pas inclus dans ce dépôt.
Les icônes, les fonds d'écran et les images sont des dessins originaux,
sans lien avec NumWorks ni avec aucun système existant.
