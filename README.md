# La Bataille de France

**La Bataille de France** : jeu vidéo open source de reconquête de la France face aux zombies, en 2030. Le projet est en phase de **conception** : ce dépôt en contient la documentation.

## Sommaire

- [Problèmes ouverts](OPEN-PROBLEMS.md) : problèmes techniques et de conception, avec leurs décisions.
- [Unités](game-elements/units/UNITS.md), [ressources](game-elements/resources/RESOURCES.md), [systèmes](game-elements/systemes/SYSTEMES.md), [zombies](game-elements/zombies/ZOMBIES.md), [constructions](game-elements/constructions/CONSTRUCTIONS.md), [lieux](game-elements/locations/LOCATIONS.md).
- Prototypes techniques : dépôt [labatailledefrance/prototypes](https://github.com/labatailledefrance/prototypes).
- [Développement](developpement/DEVELOPPEMENT.md) : dépôts du code, standard, pipelines, déploiement, contribution.

----

## Scénario


Le jeu se déroule en France, en 2030. L'humanité est en train de perdre, mais elle peut encore gagner : non pas grâce à des super-armes ou à des batailles épiques, mais par une planification rigoureuse, une logistique solide et de lourds sacrifices.

En 2020, une épidémie de virus zombie se propage depuis Moscou. La France est dépassée, dans son équipement comme dans ses doctrines de combat.

Dix ans plus tard, la **6e République** s'est restructurée. Grâce à une **planification communiste de l'économie** et à un **recrutement massif** dans les forces armées, l'outre-mer est désormais capable de soutenir la projection d'une force d'invasion vers la métropole, et l'effort de guerre qui suivra. Ce contexte reste un décor : il n'y a pas de politique simulée.

La métropole est entièrement perdue : sa population a été zombifiée, à l'exception de quelques rares poches isolées de survivants et de l'île d'Ouessant, nettoyée et tenue par l'armée (FOB Ouessant) ; les autres îles sont zombifiées. L'outre-mer a survécu intact. Avant l'effondrement, une évacuation par la mer y a conduit environ 7 millions de personnes : environ 10 millions d'humains y vivent désormais.

Les états-majors des armées se sont repliés à **Saint-Martin**, d'où ils commandent la reconquête (un décor : ni lieu ni cible en jeu). Une force d'invasion a été rassemblée : elle attend en mer d'Iroise, entre Brest et Ouessant. Elle doit débarquer avec pour objectif de reprendre Brest et de reprendre le contrôle de la FOST et de sa principale base d'opérations, puis, à partir de cette tête de pont, de reconquérir le territoire national. Le jeu commence au débarquement, sur la plage que choisissent les joueurs.

Des navires chargés de civils attendent au large de Brest. Le joueur les débarque et les installe où il veut sur le territoire reconquis, puis par tout port repris. Ces **colons** sont la main-d'œuvre de la reconquête : il faut leur reprendre des villes et des villages, les fortifier, les protéger et les approvisionner. Une colonie qui tombe est perdue, et ses habitants rejoignent les zombies.

----

## Gameplay

### Échelle :

- Le monde est à l'échelle 1:1 : distances, superficies, bâtiments et terrain correspondent à la réalité.
- Seules la France métropolitaine et les outre-mer sont simulées (sans les Terres australes et antarctiques françaises ni Clipperton, inhabitables, ni les collectivités du Pacifique : Nouvelle-Calédonie, Polynésie française, Wallis-et-Futuna). Le reste du globe est affiché, grisé ; les navires naviguent néanmoins sur toutes les mers, à vitesse réelle.
- Aucun écran de chargement en jeu : le joueur peut zoomer pour suivre l'action d'un soldat individuel, et dézoomer jusqu'à l'espace. En quelques mouvements de souris, le joueur doit pouvoir déplacer la caméra de Paris à La Réunion sans accroc.
- Commandement par ordres : le joueur peut commander une unité individuelle (un char, un soldat…) comme une armée entière, mais il ne **pilote** rien : pas de conduite au clavier ou à la manette, pas de vue à la première ou à la troisième personne. Il donne des ordres (destination, mission, trajectoire), un seul à la fois, que les unités exécutent d'elles-mêmes, en choisissant seules leurs cibles ([D-02](OPEN-PROBLEMS.md#d-02--ia-des-unités-amies)).
- Simulation en temps réel : le jeu n'est pas au tour par tour. Tout se passe en temps réel, **sans accélération** : le temps de jeu est le temps réel ([A-02](OPEN-PROBLEMS.md#a-02--accélération-du-temps)).
- Météo réelle (Météo-France) et cycle jour-nuit réel ; marées calculées et prévisibles : on planifie un débarquement sur les marées à des semaines, sur la météo à quelques jours ([A-11](OPEN-PROBLEMS.md#a-11--météo-et-marées)).
- L'intégralité de l'arsenal français est disponible : la majeure partie de l'armée est partie pour l'outre-mer. Tout l'arsenal français reste disponible, mais pas dans les quantités d'avant la guerre contre les zombies.

### Multijoueur

- Le jeu est **multijoueur seulement** et se joue avec un **client natif** pour Linux et Windows (le navigateur est abandonné depuis le 2026-11-30, macOS depuis le 2026-12-30). Il n'y a qu'**une partie officielle**, sur un serveur unique ; le code étant libre, d'autres peuvent héberger la leur. Le client s'ouvre sur un **menu principal** : Jouer mène à la partie officielle, Serveur personnalisé aux autres, Éditeur de scénario sert à écrire le scénario d'un mod (2026-12-12).
- **Pas de compte**, pour le moment : n'importe qui peut rejoindre la partie, anonymement, et l'influencer.
- **Tout le monde commande tout** : toutes les unités, tous les lieux et tous les stocks sont communs ; le dernier ordre l'emporte. Un joueur peut prendre le contrôle exclusif d'un régiment pour cinq minutes, renouvelables. Dans la documentation, « le joueur » désigne n'importe quel joueur.
- Les actions **irréversibles** (frappe nucléaire, destruction d'un barrage) sont soumises au **vote des joueurs**.
- Le monde est **persistant** : il continue de tourner quand personne n'est connecté. L'administrateur du serveur peut le remettre à zéro (nouvelle saison) ; une mise à jour du serveur le garde, sauf si elle change le contenu du jeu ou la forme de ses sauvegardes. La partie officielle, elle, ne se remet plus à zéro.
- Détails : [OPEN-PROBLEMS.md, section H](OPEN-PROBLEMS.md#h-multijoueur-et-serveur).

### Boucle de reconquête

Elle n'est pas scriptée : elle émerge des règles de base.

- Pour prendre une ville, le joueur y construit une base avancée. Il lui faut quatre chaînes logistiques entre l'arrière et le front (voir ci-dessous).
- Ces besoins le poussent à rapprocher de la zone de combat les bases arrière qui les alimentent.
- Chaque zombie abattu laisse un corps : au pied des défenses, les corps forment des rampes ; ailleurs, ils rendent malade. Il faut les évacuer et les brûler, mais la fumée de l'incinérateur attire les zombies. Plus il tourne, plus ils arrivent, et plus le combat s'intensifie.
- Le joueur doit donc sans cesse réévaluer ses positions et les améliorer, en jonglant entre les besoins du combat.
- Il ne peut pas s'y soustraire : c'est ce combat qui libère la surface habitable nécessaire pour remettre en marche les usines qui alimentent la bataille.

### Cœur du jeu : les quatre chaînes logistiques

Le cœur de la complexité du jeu est la logistique entre la base arrière et la zone de combat. Elle suit quatre axes, qui tous doivent fonctionner en même temps :

1. **Munitions et matériel** : apporter munitions et matériel aux combattants, remorquer les véhicules endommagés, remplacer au front les combattants et les véhicules perdus.
2. **Sanitaire** : évacuer les blessés (évasan), relever les combattants dont le moral est bas, les soigner et les renvoyer au combat ([A-18](OPEN-PROBLEMS.md#a-18--chaîne-sanitaire--blessures-et-usure)).
3. **Construction** : réparer et construire les structures en zone de combat.
4. **Évacuation des corps** : évacuer le volume considérable de cadavres vers les fosses communes ou les incinérateurs ([A-16](OPEN-PROBLEMS.md#a-16--gestion-des-corps)).

Toute règle nouvelle devrait nourrir au moins l'un de ces axes ; une unité ou une construction qui n'en nourrit aucun est suspecte.

----

Exigences identifiées :

- Code Rust portable
- Client natif (Bevy) pour Linux x86_64 et Windows x86_64, distribué en releases signées ; le navigateur (WebAssembly, WebGPU) est abandonné ([F-04](OPEN-PROBLEMS.md#f-04--plateformes-cibles))
- Multijoueur seulement : une partie officielle, sur un serveur unique qui fait autorité (pile native Kubernetes)
- Sans compte (pour le moment) : un pseudo libre, choisi en rejoignant la partie, pour discuter et signaler des lieux sur la carte
- Jeu 100 % open source : code sous AGPL-3.0-or-later, documentation sous CC-BY-SA-4.0, contributions sous DCO ; assets tiers du jeu officiel (mod `base`) en CC0-1.0, CC-BY-3.0, CC-BY-4.0, CC-BY-NC-4.0 ou OFL-1.1 ([F-05](OPEN-PROBLEMS.md#f-05--licence))
- Données géographiques issues de l'IGN (BD TOPO, RGE ALTI ; Licence Ouverte Etalab), OpenStreetMap en complément (licence ODbL : attribution obligatoire)
- Accessibilité, au jeu comme dans l'éditeur : police pour la dyslexie, daltonisme (filtre plein écran pour la protanopie, la deutéranopie ou la tritanopie, couleurs de la carte ; jamais l'information par la seule couleur), échelle de l'interface, contraste élevé, journal des alertes relisible, vitesse de la caméra bornée, mode épilepsie (fond du menu toujours sous trois éclairs par seconde, explosion nucléaire sans éclair ni éblouissement), volume par catégorie de son ; pas de lecteur d'écran ([C-08](OPEN-PROBLEMS.md#c-08--accessibilité))

Choix de conception :

- Vue 3D en **perspective**, caméra en orbite autour du point visé (pas de vue isométrique), qui lève le regard vers le ciel sous son orbite la plus basse (2026-12-17) ; au dézoom, carte d'état-major (une par territoire), puis le globe ([C-02](OPEN-PROBLEMS.md#c-02--niveaux-de-vue), [C-03](OPEN-PROBLEMS.md#c-03--globe))
- Direction artistique au niveau de **Project Zomboid** (modèles et arbres détaillés, textures peintes, pas de formes à facettes), effets au niveau de Factorio, nuages et champignon nucléaire volumétriques ; routes en rubans sur le relief, avec leurs marquages, et ponts générés depuis les données ([C-09](OPEN-PROBLEMS.md#c-09--routes-et-ponts-à-lécran), [E-01](OPEN-PROBLEMS.md#e-01--volume-de-contenu))
- Jeu décrit par des fichiers de données (TOML) ; mods de données et d'assets, chargés par le serveur, sans code ([E-02](OPEN-PROBLEMS.md#e-02--format-des-données), [F-03](OPEN-PROBLEMS.md#f-03--modding))
- Facilité de traduction
