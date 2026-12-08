# AtelierCV — aide

**Français** · [English](README.en.md) · [Español](README.es.md)

AtelierCV sert à dessiner un cerf-volant (armature, voile, bridage) et à calculer sa forme :
au repos, en vol au vent ou en vol plané.

**Le plus simple : en ligne, sans rien télécharger** —
[marzinp.github.io/KiteWorkshop](https://marzinp.github.io/KiteWorkshop). La dernière version s'ouvre
dans le navigateur (Chrome ou Edge conseillés) ; le bouton **Modèles** ouvre directement un cerf-volant
de la bibliothèque (Eddy, Edo, Flare, Sled, Eclipse, Mouette…). C'est le plus simple pour découvrir
l'outil, et une bonne base pour un nouveau dessin.

**Ou sur votre ordinateur** : c'est **un seul fichier**, `AtelierCV_v681.html`, à ouvrir dans un
navigateur récent, sans rien installer. Les modèles sont dans le dossier **`Modeles/`** : bouton
**Ouvrir**, puis le fichier `.json`.

> **Un outil en développement.** AtelierCV évolue encore et ses résultats ne sont **pas fiables
> tels quels** : ils donnent des **pistes** (tendances, comparaisons entre variantes, sens d'une
> correction), à confirmer en vrai. Ses principales limites :
> - **l'écoulement de l'air n'est simulé qu'en essai** : le vol au vent utilise un modèle simplifié de
>   surface portante, sans décrochage réel, couche limite, turbulence ni sillage ; la soufflerie
>   intégrée simule l'écoulement, mais reste un essai (voir « État des parties ») ;
> - **pas encore de gestion des structures entièrement souples** (parafoils, caissons) : la
>   pression intérieure des caissons existe, mais n'est pas validée ;
> - la toile, l'armature et le vent restent des modèles : frottement, coutures, ourlets,
>   connecteurs et tissus réels sont approchés.

Partout, le petit **ⓘ** donne l'explication d'un réglage ; la plupart des valeurs se règlent au
curseur, et un clic sur la valeur permet d'en taper une (au-delà des bornes si besoin).

L'interface existe en français, en anglais et en espagnol (choix dans l'en-tête).

## État des parties

**Solide** — à utiliser en confiance, dans les limites ci-dessus :
- dessin par plans, symétrie, « Vérifier le cerf-volant » et « Symétriser », panneaux et coutures, découpe des baguettes et jonctions ;
- forme au repos : armature, toile, câbles et brides ;
- patrons à plat (.dxf), rapport de calcul, bibliothèque de matériaux.

**Délicat** — marche sur la plupart des modèles, résultats à regarder de près :
- vol au vent : sur un cerf-volant souple, forme et orientation peuvent osciller sans se figer
  (« équilibre oscillant » : le verdict porte sur la moyenne), ou le couplage décrocher
  (« tours alternés » : résultat approché) ;
- sondes de stabilité (tangage, roulis, lacet) ;
- vol plané et son optimisation ;
- calcul sur GPU : plus rapide, mais certains modèles (longue traîne, Dazzle) restent plus sûrs sur le processeur.

**Expérimental** — une piste, pas une mesure :
- soufflerie intégrée : bien éprouvée pour la force d'une traîne (Dazzle, Kiteman) ; les échanges de
  pression pour un cerf-volant sans traîne sont encore en essai ;
- traîne approchée par des rubans (sans carte graphique compatible) : à ± 25 % de la soufflerie ;
- pression intérieure des caissons ; export vers FluidX3D ;
- échanges avec PanelSearch (encore peu éprouvés).

## L'écran

- **À gauche — Dessin** : les couches, les outils, les réglages de ce qui est sélectionné.
- **Au centre — Calcul** : les conditions de calcul, le bouton **Calculer**, puis le bilan
  (tensions, efforts dans les tubes et les câbles, masses, vent, conseils).
- **À droite — les vues** : le dessin à plat (Dessus, Face, Côté) et la vue 3D, qui montre le
  résultat (couleurs = tension de la toile ; tubes bleus en compression, rouges en traction).

En haut : Nouveau, Ouvrir, Enregistrer (.json), exports (patrons à plat en DXF, rapport de
calcul en HTML, nomenclature), la bibliothèque, la langue, le thème, Annuler (Ctrl+Z).

## Dessiner

On travaille sur une couche à la fois ; les autres restent visibles et servent d'accroche.

| Couche | Outils |
|---|---|
| **Armature** | Baguette (tube, jonc ou latte plate), Câble, Ligne de construction |
| **Bridage** | Bride / ligne, Queue, Lest |
| **Voilure** | Forme (un clic par sommet), Cercle, Couture (découpe en panneaux), Liaison (voile ↔ armature), Monter |

- **Plans** : Dessus = plan XY, voile vue côté intrados, avant du cerf-volant vers le haut ;
  Face = vue depuis l'avant ; Côté = profil. Z est vertical.
- **Points** : un point partagé par plusieurs éléments devient un **nœud** (connecteur).
  Le sélectionner pour choisir son type : **rigide** (soudé), **rotule**, **coulisse**
  (l'élément qui le traverse y glisse, comme dans un manchon) ou **libre**.
  Un nœud peut aussi être **Point fixe** (ancrage au sol) ou **Anneau** (où la ligne s'attache).
- **Bords de voile** : ourlet, fourreau sur une baguette, ou bord lié à un câble.
- **Symétrie** : on dessine le côté gauche (X négatif), le côté droit suit. Le bouton
  **Symétriser** reconstruit le côté droit d'un dessin existant.
- **Isoler** : n'afficher qu'une forme pour la retoucher, dans son propre plan si elle est inclinée.
- **Baguettes** : matériau et section dans la bibliothèque, **surlongueur** (précontrainte),
  **Droite au repos** (décochée : la courbe dessinée est sa forme libre), et **tenue dans la toile** :
  aux extrémités seulement (avec ou sans rotules : écarteur, whisker), aux nœuds intermédiaires,
  en appui (côté intrados ou extrados, toile accrochée ou non), en fourreau ouvert (à un bout ou aux
  deux), en fourreau fermé (latte : la surlongueur tend la toile).
- **Voiles** : tissu (bibliothèque), patron, trous et renforts ; case **Quille** (hors du calcul au
  repos) et case **Caisson** (parafoil : peau gonflée par la pression intérieure).

## Souris et clavier

Les mêmes gestes valent dans la vue de dessin et dans la vue 3D.

| Geste | Effet |
|---|---|
| **Clic** | sélectionner une forme entière, quelle que soit sa couche (la couche active passe en premier, puis bascule sur celle de la forme) ; avec un outil, poser un point (il s'accroche aux points, milieux et tracés proches) |
| **Glisser** une forme sélectionnée | la déplacer (les formes accrochées à ses nœuds suivent ; si leur famille est masquée, elles restent visibles en pointillé tant que la forme est sélectionnée) |
| **Poignées** du cadre de sélection | carrés : mettre à l'échelle (coin : proportionnel, côté : une direction, depuis le coin ou le côté opposé) ; **re-clic** sur la forme : rotation aux coins (Maj : par 15°), inclinaison aux côtés, centre de rotation déplaçable (aimanté aux points). Vues à plat seulement ; une forme sur l'axe ne tourne que dans la vue Côté |
| **Clic** sur un nœud (petit carré gris) | le sélectionner pour le régler (liaison, point fixe, anneau, jonction) ; re-clic : forme suivante |
| **Glisser** un nœud | le déplacer, directement (les formes qui le partagent suivent, en pointillé si leur famille est masquée) |
| **Flèches X, Y du gizmo** (en bas à gauche du cadre) | déplacer la sélection le long d'un seul axe ; flèche pointillée : en profondeur |
| **Glisser dans le vide** ou sur une forme non sélectionnée | déplacer la vue |
| **Ctrl+glisser** (Cmd sur Mac) | fenêtre de sélection : de gauche à droite = formes entièrement dedans, de droite à gauche = formes touchées |
| **Ctrl+clic** | ajouter ou retirer de la sélection ; en édition des points : sélectionner plusieurs points |
| **Double-clic** sur une forme | éditer ses points (poignées de courbe comprises) ; **Échap** ou un clic dans le vide pour terminer (glisser dans le vide fait défiler sans sortir). Les nœuds (points partagés) sont des carrés, les points de contrôle des ronds. Glisser le tracé : la courbe se déforme pour passer par la souris. Un point se règle anguleux (Casser), lisse ou symétrique (poignées de même longueur) |
| **Double-clic**, en édition des points | sur un point : le retirer de cette forme (un nœud reste aux autres) ; sur le tracé : ajouter un point (sur un croisement : nœud commun aux deux tracés). Double-clic rapide seulement : un second clic plus lent reprend le point |
| **Clic droit** (sans glisser) | sur un bord de voile : son menu (ourlet, fourreau, câble, couture) ; pendant un tracé : l'annuler |
| **Alt** maintenu | pas d'aimantation (point posé librement) ; **Alt+clic** : la forme de dessous |
| **Clic droit glissé** | tourner (vue 3D et perspective) ou déplacer la vue (vues à plat) |
| **Maj+clic droit**, **bouton du milieu** ou **Espace+glisser** | déplacer la vue |
| **Molette** | zoom (vers le curseur ; en 3D vers la croix orange, le pivot) |
| **Double-clic dans le vide** | recadrer sur le cerf-volant (pendant un tracé de forme : le fermer) |
| **F** | placer le pivot sur la sélection ou sur le point sous la souris |
| **Maj** pendant un glissé de la flèche de profondeur | mouvement fin (÷ 10) |

| Touche | Effet |
|---|---|
| **Ctrl+Z** / **Ctrl+Y** | annuler / rétablir |
| **Suppr** | effacer la sélection |
| **Échap** | terminer l'édition des points, annuler le tracé en cours, vider la sélection, sortir d'Isoler |
| **Entrée** | fermer une forme en cours (3 sommets au moins) |
| **Chiffres** pendant un tracé | taper une longueur exacte, puis Entrée |
| **Flèches** | déplacer la forme sélectionnée, ou en édition des points le point sélectionné (1 mm, Maj : 10 mm, sans aimantation) |
| **D** | dupliquer la sélection |
| **V** sélection · **U** baguette · **B** câble · **L** ligne · **R** bride · **T** forme · **O** cercle · **C** couture | choisir l'outil |

## Vérifier avant de calculer

**Vérifier le cerf-volant** (en haut du cadre Dessin) liste ce qui empêcherait un calcul juste : points non raccordés, câbles
qui passent par un point libre, patrons incohérents, lattes coudées, noms en double… La plupart
des lignes ont un bouton qui corrige (Raccorder, Recouper, Aligner, Renommer…).

## Calculer

Choisir les conditions au centre, puis **Calculer** :

- **Au repos (au sol)** : la forme sous les seules précontraintes (surlongueurs, tension des
  câbles). Les quilles en sont exclues. Un cerf-volant sans armature (parafoil) n'en a pas.
  La forme au repos obtenue est gardée dans le fichier : le calcul suivant repart d'elle.
- **Tenu par la ligne (traction)** : une traction répartie sur la toile, à l'opposé de la ligne.
- **En vol, vent de face horizontal** : le vrai vent (vitesse en km/h), le cerf-volant trouve
  son orientation au bout de sa ligne, puis sa forme sous le vent, tour après tour. Le bilan donne
  la qualité du vol, un conseil de bride et la stabilité (lacet, roulis, tangage). Options :
  poids, queues, traînée des brides.
- **Vol plané (sans ligne)** : l'assiette où le cerf-volant plane stable, sa vitesse, sa pente et
  sa finesse (frottement de la toile réglable), la polaire, le meilleur plané et le **centrage** :
  de combien déplacer le centre de gravité, et quelle masse de lest poser au nez ou à l'arrière.
  Le bouton **Optimiser le plané** ajuste la masse du lest (le seul, ou celui coché « À optimiser ») par de vrais
  calculs de plané, essai après essai, jusqu'à la meilleure finesse en plané stable ; les autres lests
  (par exemple le poids de la ligne à l'anneau) restent fixes. Si le lest pend à l'anneau, une
  seconde passe déplace l'anneau le long de la bride, masse fixée. Le dessin ne change qu'avec « Appliquer ».

**Profil de calcul** : Estimation (rapide, maille grossière) ou Standard. En cas de doute
sur un résultat, refaire le calcul en Standard.

Le calcul est un modèle : toile et armature sont bien calculées ; l'air l'est de façon simplifiée
(pas de décrochage ni de couche limite). Il sert surtout à **comparer des variantes** et à trouver
**dans quel sens corriger** (tension, bridage, centrage).

## Comment ça calcule

- **Le modèle.** Chaque voile est découpée en petits triangles (la *maille* ; plus la finesse est
  grande, plus ils sont petits). La toile est un tissu qui a sa raideur propre en chaîne, en trame
  et en biais, et qui ne résiste pas à la compression (elle fait des plis) ; elle a aussi une petite
  raideur en flexion, comme une feuille de papier (réglable par tissu, mesurable par l'essai du
  porte-à-faux), qui compte surtout pour les planeurs légers peu tendus. Tubes et lattes sont
  des poutres (traction, compression, flexion, torsion) ; câbles, brides et ourlets ne travaillent
  qu'en traction. Les connecteurs relient tout cela selon leur type.
- **La recherche de l'équilibre (relaxation dynamique).** Le calcul fait bouger tous les nœuds pas
  à pas, comme un objet qu'on lâche et qui s'amortit, jusqu'à ce que les forces s'annulent partout.
  Chaque pas est une **itération**.
  - **Tolérance** : l'écart de force qu'on accepte à la fin, rapporté aux efforts du cerf-volant
    (0,001 = 0,1 %). Plus petite = plus juste, mais plus long.
  - **Itérations max** : le calcul s'arrête là s'il n'a pas fini (« non convergé »).
  - **Amorce de flambement** : un tout petit défaut de départ, pour qu'un tube trop comprimé
    flambe du bon côté au lieu de rester droit en équilibre instable ; une sonde vérifie ensuite
    qu'aucun tube n'est resté droit au-delà de sa charge de flambement.
  - **Masses allégées** : un réglage du calcul qui accélère la convergence ; il ne change pas le
    résultat.
- **Le vent (méthode des anneaux tourbillonnaires).** La surface est découpée en panneaux portant
  chacun un tourbillon ; on en déduit la pression sur chaque panneau, donc la portance, la traînée
  induite et le centre de poussée. La pression suit la toile quand elle se déforme et est remise à
  jour régulièrement (*fréquence du couplage*). Le décrochage est approché panneau par panneau.
  Le vol au vent alterne : orientation du cerf-volant au bout de sa ligne, puis forme sous le vent,
  jusqu'à ce que rien ne bouge plus d'un tour à l'autre.
- **Le vol plané.** Pour chaque assiette, le moment de l'air autour du centre de gravité ; le plané
  stable est là où il s'annule en ramenant le cerf-volant. La vitesse est celle où l'air porte le
  poids ; la pente vient de la traînée (induite + frottement estimé).
- **Processeur ou carte graphique.** Le calcul tourne normalement sur le processeur, à part, pour
  que la page reste utilisable. **Calcul sur GPU** le confie à la carte graphique (navigateur
  compatible WebGPU) : mêmes équations, plus rapide sur les gros modèles. D'une machine à l'autre,
  le nombre d'itérations et le dernier chiffre des résultats peuvent varier un peu.
- **Forme au repos enregistrée.** Le résultat au repos est gardé dans le fichier ; tant que le
  cerf-volant n'a pas changé (brides exceptées), le calcul suivant repart de lui et finit vite.

## Pour les ingénieurs cerfs-volistes : méthode, validation, problèmes ouverts

Cette partie s'adresse aux lecteurs qui ont une formation d'ingénieur ou d'aérodynamicien. Les
remarques, objections et surtout les **mesures** (tension de ligne, angle de ligne, incidence en
vol, déformations) sont les bienvenues : c'est ce qui manque le plus à l'outil.

**Structure.** La voile est une membrane triangulée à raideur orthotrope (chaîne, trame, biais),
sans raideur en compression (les plis sont modélisés : leur direction suit la tension restante)
et avec une petite raideur en flexion. Tubes et lattes sont des poutres (traction, flexion,
torsion), câbles et brides ne travaillent qu'en traction, fourreaux et appuis sont des contacts.
L'équilibre statique est trouvé par relaxation dynamique (intégration explicite en pseudo-temps,
vitesses remises à zéro). Les équilibres sont vérifiés : une sonde de flambement refuse un tube
resté droit au-delà de sa charge d'Euler, et une petite amorce, de la forme de la charge du vent,
fait choisir la branche physique aux structures à deux équilibres (traverses cintrées, dièdres).

**Air.** Méthode des anneaux tourbillonnaires, stationnaire, sur la surface déformée, résolue par
itérations (GMRES) ; efforts par Kutta–Joukowski sur les arêtes des panneaux. L'écoulement
décollé n'est pas calculé : chaque panneau passe de la pression en écoulement attaché à un
coefficient de plaque plane entre environ 12° et 35° d'incidence locale. La pression suit la toile
par un opérateur linéarisé, sous-relaxé.

**Vol.** Une boucle aéroélastique statique : (1) le cerf-volant, figé, est tourné autour du point
de traction jusqu'à ce que le moment de l'air, du poids et des traînées s'annule avec une pente
qui le ramène ; (2) sa forme est recalculée sous cette charge ; on recommence jusqu'à ce
qu'incidence et effort à la ligne ne bougent plus. Les sondes de stabilité donnent les moments de
rappel en tangage, roulis et lacet.

**Cerfs-volants semi-souples : le plus difficile.** Une toile qui bat n'a pas d'équilibre
statique, et un modèle de surface portante stationnaire ne décrit pas une traîne qui bat. Trois
réponses à ce jour :
- **équilibre statistique** : quand la toile ne s'arrête pas, le calcul attend que l'effort moyen
  à la ligne soit stable, puis relâche la forme moyenne sous pression figée ; le verdict est jugé
  sur la fluctuation mesurée de l'effort à la ligne ;
- **soufflerie intégrée** : un solveur d'écoulement de Boltzmann sur réseau, sur la carte
  graphique, couplé à une traîne « vivante » (masse, raideur, lattes) qui bouge dans l'air pas à
  pas ; l'effort moyen à ses attaches est ensuite appliqué dans le vol au vent ;
- **traîne approchée par des rubans** (sans carte graphique compatible) : chaque morceau de
  traîne devient des rubans virtuels en équilibre traînée–poids, avec un frottement calé sur les
  mesures en soufflerie (Dazzle, Kiteman) ; ne rend ni la portance ni les efforts latéraux.
Calculer une grande traîne « comme le reste de la voile » (pression figée) la mettait en travers
du vent et retournait le cerf-volant : ce choix n'est plus proposé quand la traîne a plus de toile
que la tête.

**Intégrité.** Chaque défaut trouvé devient un cas d'un banc d'essai de non-régression (une
centaine de cas, passés avant chaque version) ; les résultats sur processeur et sur carte
graphique sont comparés ; les limites sont écrites en tête de cette aide. Un problème ouvert, dit
franchement : sur un cerf-volant cellulaire (Cody), la tolérance du calcul compte peu, mais la
**finesse du maillage** déplace le centre de poussée calculé d'environ 6 % de la corde ; le moment
de rappel en tangage étant faible, l'incidence calculée va alors de 6° à 13°. C'est à l'étude.

## Pistes de travail

- Sur les cerfs-volants cellulaires (Cody), le centre de poussée calculé dépend de la finesse du
  maillage : en trouver la cause (découpage en anneaux tourbillonnaires, bords de fuite des
  cellules, ou toile qui bat).
- Une vraie mesure de stabilité pour les cerfs-volants qui volent en mouvement (bebean balinais,
  longues traînes) : amortissement, cycles — les sondes de stabilité actuelles sont statiques.
- Une pression qui suit la traîne pendant un tour, au lieu d'être figée.
- La comparaison avec des mesures réelles : un iFlite à construire, et toutes les mesures que vous
  m'enverrez.

**Collaborer.** L'outil est développé dans un dépôt privé (sources, banc d'essai, historique).
Les contributeurs sont les bienvenus, sur demande : écrivez-moi par GitHub ou Facebook.

## Après le calcul

- **Tendre les câbles** : raccourcit les câbles mous jusqu'à la tension voulue.
- **Patrons à plat (.dxf)** : la coupe de chaque panneau, prête pour la découpe.
- **Rapport de calcul (.html)** : tout le bilan et la vue 3D, avec le fichier du cerf-volant
  inclus (on peut le récupérer depuis le rapport).
- **PanelSearch** : envoie une voile à l'outil compagnon PanelSearch, pour chercher son panneautage.

## Soufflerie intégrée (essai)

AtelierCV a sa propre soufflerie (intégrée au fichier d'AtelierCV) : elle
calcule l'air autour de la toile sur la carte graphique (navigateur compatible WebGPU) et s'ouvre à côté du dessin.
- **Cerf-volant à traîne** (réglage de la traîne sur « soufflerie ») : « Calculer » envoie le cerf-volant, la soufflerie
  mesure la force de la traîne qui bat, puis AtelierCV l'applique à ses attaches dans le vol au vent. C'est l'usage le
  mieux éprouvé (Dazzle, Kiteman). Sans carte graphique compatible, la traîne est approchée par des rubans.
- **Cerf-volant sans traîne** : « Envoyer à la soufflerie », ou « Échanges de pression avec la soufflerie » pour refaire
  le vol au vent avec la pression mesurée jusqu'à ce que les forces ne bougent plus. Encore expérimental.
- Finesse selon le profil de calcul : 32 mailles en Estimation, 48 en Standard.

## Soufflerie numérique FluidX3D

FluidX3D est un simulateur d'écoulement de l'air qui tourne sur la carte graphique, écrit par Moritz Lehmann
(https://github.com/ProjectPhysX/FluidX3D). Il est gratuit pour un usage personnel, éducatif ou de recherche publique ;
l'usage commercial ou militaire est interdit (voir LICENSE.md dans FluidX3D). AtelierCV ne l'inclut pas : il faut
l'installer et le compiler une seule fois. Ensuite, chaque cerf-volant passe en soufflerie sans recompiler.

### Ce qu'il faut

- Une carte graphique compatible OpenCL (NVIDIA, AMD ou Intel) avec son pilote à jour ; 4 Go de mémoire graphique ou plus conseillés.
- Windows : Visual Studio Community (gratuit), avec la charge de travail « Développement Desktop en C++ ».
- Linux : g++, make et le pilote OpenCL de la carte (paquet ocl-icd-opencl-dev, plus le pilote du fabricant).

### Installation (une fois)

1. Télécharger FluidX3D : sur sa page GitHub, bouton « Code » puis « Download ZIP », et décompresser.
2. Dans AtelierCV : **Alt + clic** sur Exporter → « Soufflerie FluidX3D (.stl) ». En plus des fichiers du cerf-volant,
   on obtient le réglage `atelier_fluidx3d.cpp` et ce guide.
3. Ouvrir `FluidX3D/src/setup.cpp`. Il contient une série d'exemples `void main_setup()`, tous entre `/*` et `*/`
   sauf un : mettre celui-là aussi en commentaire, puis coller tout le contenu de `atelier_fluidx3d.cpp` à la fin du fichier.
4. Ouvrir `FluidX3D/src/defines.hpp` :
   - mettre en commentaire (ajouter `//` devant) : `#define BENCHMARK`
   - activer (enlever le `//` devant) : `#define FP16S`, `#define EQUILIBRIUM_BOUNDARIES`, `#define SUBGRID`,
     `#define FORCE_FIELD`, `#define INTERACTIVE_GRAPHICS`
5. Compiler :
   - Windows : ouvrir `FluidX3D.sln` dans Visual Studio, choisir « Release », puis Déboguer → Exécuter sans débogage (Ctrl + F5).
   - Linux : dans `make.sh`, choisir la ligne de compilation « with X11 » (fenêtre interactive), puis lancer `./make.sh`.

Au tout premier lancement, FluidX3D ne trouve pas encore de cerf-volant : c'est normal.

### Pour chaque cerf-volant

1. Dans AtelierCV, calculer la forme, de préférence en vol au vent, puis Exporter → « Soufflerie FluidX3D (.stl) » (clic simple).
2. Copier `atelier_soufflerie.txt` dans `FluidX3D/stl/` (créer le dossier s'il manque), en remplaçant l'ancien. Ce fichier unique contient les réglages, puis la voile et l'armature.
3. Relancer FluidX3D (`FluidX3D.exe` dans `FluidX3D/bin/`, ou Ctrl + F5 dans Visual Studio). Pas besoin de recompiler.

Dans la fenêtre : P lance ou met en pause, H affiche l'aide des touches, les touches 1 à 7 changent l'affichage
(lignes de flux, tourbillons…). La console affiche régulièrement la traînée, la portance et leurs coefficients.

### Réglages en tête de atelier_soufflerie.txt (sans recompiler)

- `n` : finesse, en mailles sur la longueur du cerf-volant (75 par défaut). La mémoire suit n³, le temps de calcul n⁴ environ.
- `amont`, `aval`, `largeur`, `hauteur` : taille de la soufflerie, en longueurs du cerf-volant (1, 2,5, 2,5, 2,5).
  Garder au moins 1 en amont.
- `d` : nombre de domaines, pour forcer la découpe de la grille (calculé seul d'après la carte graphique).

### Lire les résultats

- Comparer surtout en relatif (deux réglages d'un même cerf-volant) : à ces tailles, les valeurs absolues restent approximatives.
- Les tubes sont grossis pour être vus par la grille : leur traînée est surestimée.
- Les brides ne sont pas en soufflerie : ajouter leur traînée, donnée par AtelierCV (« Traînée et poids des brides »).

## Bibliothèque

Matériaux, tubes et joncs, câbles, tissus et profils de calcul. Une **référence** choisie sur un
élément peut être modifiée ensuite ; **Appliquer la bibliothèque au projet** met à jour les
éléments qui la suivent. Les fiches personnelles ne sont jamais écrasées par les nouvelles
fiches d'usine.

## Licence

AtelierCV © 2026 Pierre Marzin, sous licence GNU GPL v3.0 (fichier `LICENSE`) : libre d'usage,
d'étude, de modification et de partage ; toute version modifiée diffusée doit rester sous la même
licence, avec ses sources et le nom de l'auteur. Les cerfs-volants que vous dessinez vous appartiennent.
