# Lieux

Index des lieux d'intérêt de la carte. Ce sont des sites réels, tirés des données (IGN en priorité, OpenStreetMap en complément), qui donnent au joueur une capacité nouvelle une fois tenus par une garnison : frappe nucléaire, électricité, logistique aérienne, ferroviaire ou navale, stocks, production, soins, eau potable.

----

## Liste

| Lieu | Fiche | Ce que le lieu apporte | Garnison (du génie, sauf mention) |
|---|---|---|---|
| CTM de Rosnay | [ctm-rosnay.md](ctm-rosnay.md) | Ordres de tir des M51 des SNLE. | 10 |
| Centrales nucléaires (CNPE) | [cnpe.md](cnpe.md) | Électricité dans leur région, une fois redémarrées. | 100, pour le redémarrage seulement |
| Barrages hydroélectriques | [barrages.md](barrages.md) | Électricité dans leur région ; destruction possible pour noyer la vallée. | 10, pour le redémarrage seulement |
| Bases aériennes et aéroports | [bases-aeriennes.md](bases-aeriennes.md) | Stationnement d'aéronefs et logistique aérienne, selon la longueur de piste et le nombre d'emplacements. | 100 ; 10 pour un aérodrome secondaire ; aucune pour une piste sommaire |
| Gares | [gares.md](gares.md) | Logistique ferroviaire de gare à gare. | 10, du régiment de chemin de fer |
| Ports | [ports.md](ports.md) | Logistique navale et débarquement des colons, selon le tirant d'eau, les quais et la marée. | 100 (commerce, militaire) ; 10 (pêche, plaisance) ; de la brigade portuaire |
| Mairies et communes | [mairies.md](mairies.md) | Vue contrôle : statut de chaque commune (cosmétique) ; dépôt des ressources des colons de la commune. | — |
| Poches de survivants | [survivants.md](survivants.md) | Civils secourus. | — |
| FOB Ouessant | [fob-ouessant.md](fob-ouessant.md) | L'île entière, base avancée tenue dès le début : aérodrome (chasse, transport, hélicoptères), dépôt de largage, port, hôpitaux de campagne, camps, dépôt avancé, garnison (un régiment). | déjà tenue |
| Bases et dépôts militaires | [bases-militaires.md](bases-militaires.md) | Stocks partiels, logement des soldats, atelier de maintenance ; bases navales, dont l'Île Longue. | 10 (100 pour une base navale, de la brigade portuaire, ou de l'ALAT) |
| Raffineries et dépôts pétroliers | [raffineries.md](raffineries.md) | Raffinage du pétrole brut importé en carburants ; stocks de carburant. | 10 |
| Usines d'armement | [usines-armement.md](usines-armement.md) | Production de munitions, poudres, missiles, blindés, navires, aéronefs. | 10 |
| Hôpitaux | [hopitaux.md](hopitaux.md) | Chirurgie des blessés graves, grande capacité. | 10 |
| Usines d'eau potable | [eau-potable.md](eau-potable.md) | Eau potable des communes desservies. | 10 |

## Carte et calques

Les lieux sont notés sur la carte du jeu, **à plat comme sur le globe**, par **catégorie**, chacune avec son bouton (afficher, masquer) ([C-02](../../OPEN-PROBLEMS.md#c-02--niveaux-de-vue)). Tous les lieux de cette liste sont affichés, poches de survivants et FOB Ouessant comprises ; la FOB a sa propre catégorie, et son nom, **FOB Ouessant**, est écrit sur la carte. Les poches et la FOB viennent du **scénario** : le serveur les envoie au client au handshake, la chaîne de données ne les écrit plus (2026-12-03).

- **Lieux fixes** : une catégorie par fiche ci-dessus ; les pistes aériennes réunissent bases, aéroports et aérodromes secondaires.
- **Couches dynamiques**, avec les mêmes interrupteurs : statut des communes (la **vue contrôle**, découpée par commune, chaque commune opaque de sa couleur avec une étiquette : nom, zombies en vie, cadavres, colons ; 2026-12-12), colons (combien vivent dans chaque logement habité ; 2026-12-25), densité de zombies (sur la carte et le globe seulement, opaque là où sont des zombies : le territoire repris d'un coup d'œil), régions électriques (la couche **Électricité** : communes claires, dans le noir ou en redémarrage, avec leur centrale et leur eau ; elle remplace la vue contrôle, une seule des deux à la fois ; 2026-12-25), routes coupées et ponts détruits, ponts à charge limitée, **ports** (garnison, navires arrêtés, quais et eau à cette heure ; 2026-12-26), minés ou déminés, constructions (des joueurs, ou bâties au départ par le scénario : dépôts, hôpitaux de campagne, incinérateurs, fosses communes, ateliers ; un symbole par rôle, dans un cadre carré, et le nom sous le curseur ; 2026-12-25), alertes, météo (vent, pluie, neige et brouillard en signes ; 2026-12-25 ; à venir : l'état de la mer ; annuaire des marées au clic sur un port).
- **Catégories** : objets `categorie_lieux` du mod `base` (pictogramme, couleur, forme pour qui ne distingue pas les couleurs, visible ou non par défaut, nom toujours écrit ou non, écart entre deux lieux à l'écran) ; un mod peut en ajouter, et un **scénario** peut ajouter des lieux à toute catégorie (2026-12-26).
- **Listes géographiques** écrites à la main (identifiants BD TOPO) : entrées de la publication des tiles, dans `beta1-datachain` ; sauf les poches de survivants et la FOB, qui viennent du scénario.
- **Interrupteurs** propres à chaque joueur, gardés dans ses préférences locales ; rien côté serveur.
- **Catégories denses** (mairies, gares, ports de plaisance, aérodromes, hôpitaux) : seuls les sites principaux quand on dézoome, comme une carte routière, sur la carte comme sur le globe. Les **mairies** sont masquées par défaut. Le critère vient des **données**, sans liste écrite à la main : la garnison que demande le type du lieu, puis les habitants des environs ; un lieu trop près, à l'écran, d'un plus important attend qu'on s'approche (2026-12-26, recommandation adoptée par défaut, révisable).

## Structure d'une fiche de lieu

Identité, Rôle en jeu, Prise de contrôle, Remise en service (s'il y a lieu), Données, Décisions, Questions ouvertes.

## Règles communes

- Les lieux sont **connus dès le début** de la partie et visibles sur la carte, y compris en vue simplifiée et sur le globe ([C-02](../../OPEN-PROBLEMS.md#c-02--niveaux-de-vue)).
- **Garnison du génie** : un lieu n'est utilisable que si une garnison du génie, d'un effectif minimal propre au type de lieu (tableau ci-dessus), s'y trouve. La garnison suffit : des zombies dans l'emprise n'empêchent pas l'usage. Dès que la garnison passe sous l'effectif minimal (pertes, blessés), le lieu est inutilisable. Le génie militaire ([sapeurs](../units/infanterie/sapeur.md)) et les [équipes de génie civil](../units/soutien/equipes-genie-civil.md) ont les mêmes compétences de génie ; le premier a en plus des compétences militaires. Les deux comptent pour la garnison, sauf dans les gares et les ports. **Exceptions** : une gare n'est tenue que par le **régiment de chemin de fer**, un port que par la **brigade portuaire** ([G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)).
- **Communes** : un lieu appartient à **toutes** les communes qu'il touche (Roissy, une grande base, un port). Il a donc le courant, et un hôpital l'eau du robinet, dès qu'**une seule** de ses communes les a (2026-12-26, recommandation adoptée par défaut, révisable).
- **Statut des communes** : la couleur d'une commune dans la vue contrôle (rouge : zombies ; jaune : cadavres ; vert : reprise, 2026-12-12) est **purement cosmétique**. Elle n'a aucun effet sur le jeu, et en particulier pas sur l'usage des lieux ([mairies.md](mairies.md)).
- Chaque lieu a une **barre de vie**, comme toute construction ; endommagé mais pas détruit, il continue de fonctionner.
- Un lieu tombé aux mains des zombies reste intact : sans humain, les zombies n'attaquent pas les constructions ([SYSTEMES.md](../systemes/SYSTEMES.md#simulation-par-tiles)). Il peut être repris.
- Les infrastructures à remettre en service sont listées dans [CONSTRUCTIONS.md](../constructions/CONSTRUCTIONS.md#infrastructures-à-remettre-en-service).

## Décisions

- Un lieu est utilisable quand une garnison du génie, militaire ou civil, de l'effectif minimal requis s'y trouve : 10 pour une gare (régiment de chemin de fer, depuis le 2026-11-29), 100 pour un grand port (commerce, militaire), 10 pour un port de pêche ou de plaisance (brigade portuaire, depuis le 2026-11-29), 100 pour un aéroport ou une base aérienne, 100 pour une CNPE, 10 pour les autres lieux.
- (2026-11-29) Exceptions à la garnison du génie : gares tenues par le **régiment de chemin de fer** seul, ports par la **brigade portuaire** seule, aux mêmes effectifs ; une base navale, avec son port, est tenue par la brigade portuaire. Leurs soldats ne comptent comme génie que pour ces lieux.
- La garnison suffit, même avec des zombies dans l'emprise. Sous l'effectif minimal, le lieu est aussitôt inutilisable.
- Centrales (CNPE, barrages) : la garnison n'est exigée que pour le redémarrage.
- Une piste sommaire construite par le joueur n'exige aucune garnison.
- Un lieu à cheval sur plusieurs communes appartient à toutes.
- Le statut des communes est cosmétique et n'influence pas le gameplay.
- (2026-11-27) Nouvelles catégories : bases et dépôts militaires, raffineries et dépôts pétroliers, usines d'armement, hôpitaux, usines d'eau potable ; carrières et scieries plus tard.
- Garnison d'un aérodrome secondaire : 10 ; une base navale avec son port, ou une base de l'ALAT, est un seul lieu, garnison 100 (2026-11-27, recommandation adoptée par défaut, révisable).
- **Groupes électrogènes** : un hôpital, une usine, une raffinerie ou une usine d'eau potable situé dans une région éteinte peut tourner sur groupes électrogènes, alimentés en Gazole routier (2026-11-27, recommandation adoptée par défaut, révisable). Ils démarrent seuls dès que le lieu est tenu ; à sec, il ne sert plus et une alerte le dit (2026-12-25).
- (2026-11-27) Chaque catégorie de lieux et chaque couche dynamique a son interrupteur sur la carte (voir *Carte et calques*).
- (2026-11-29) Tous les lieux répertoriés sont affichés en vue carte **et sur le globe**, un bouton par catégorie. Nouveau lieu : la **FOB Ouessant**, tenue dès le début, dans sa propre catégorie.
- (2026-11-29) Sur le globe aussi, les **catégories denses** (mairies, gares, aérodromes, ports de plaisance) n'affichent que leurs **sites principaux** au dézoom ; certaines catégories sont **masquées par défaut** : les **mairies** (environ 35 000), les autres visibles (recommandation adoptée par défaut, révisable).

- **Ce qui compte et ce qui ferme** (2026-12-25, recommandations adoptées par défaut, révisables) :
  - comptent les personnes **à pied, aptes, dans l'emprise** du lieu : pas celles d'un véhicule, ni les blessés graves, ni les soldats en débandade. Un chef de groupe d'infanterie n'est pas du génie : il faut dix sapeurs ou ouvriers, pas un groupe de dix ;
  - sous l'effectif, tout ferme aussitôt, **stocks compris** : rien ne se prend ni ne se dépose dans un lieu sans garnison ;
  - l'**outre-mer** est tenu d'office par ses habitants ;
  - la carte cerne d'un **anneau** les lieux à garder, entier quand ils sont tenus ; sous le curseur, une **bulle** dit qui il manque.
- Les types de lieux (emprise, effectif, qui les tient) sont des objets `lieu` du mod `base` ; un grand port, une base navale et un aéroport sont reconnus à leur **nom**, en attendant que les données disent leur nature. Ont leur garnison en beta 1 : CTM, bases militaires et navales, camps, ports, aérodromes et aéroports, hôpitaux, raffineries et dépôts pétroliers, centrales, barrages, usines d'eau potable, usines d'armement et gares (2026-12-25, recommandation adoptée par défaut, révisable).

## Questions ouvertes

- Aucune pour l'instant.
