# Ports

## Identité

- Type : ports de commerce, ports militaires, ports de pêche et de plaisance.
- Liste : tous les ports réels, tirés des données. Brest est le premier port du joueur.

## Rôle en jeu

- Un port tenu permet une **logistique navale** : déchargement des navires venus d'outre-mer (dont les importations, [G-03](../../OPEN-PROBLEMS.md#g-03--importations)) et liaisons maritimes entre ports de métropole. La force d'invasion, elle, débarque aussi sans port, par les navettes des [engins de débarquement](../units/naval/engins-de-debarquement.md) (2026-12-15).
- **Importations** : un grand port par territoire d'outre-mer reçoit un arrivage au début de la partie, puis tous les quatorze jours ([G-03](../../OPEN-PROBLEMS.md#g-03--importations)) : ce que livrent d'autres pays, et ce que le territoire produit (vivres, soins, habillement, matériaux). Tenu d'office par ses habitants, il n'attend pas de garnison (2026-12-25, recommandation adoptée par défaut, révisable).
- **Fret** : un navire à cales charge dans un port tenu et décharge dans un autre, une fois ou en navette. Il s'arrête au plus près et travaille au débit du port : élevé dans un port de commerce ou militaire, faible dans un port de pêche ou de plaisance (2026-12-25, recommandation adoptée par défaut, révisable, [D-03](../../OPEN-PROBLEMS.md#d-03--logistique-automatisée)).
- **Grues** : le fret voyage tel qu'il est emballé. Un port de commerce, une base navale ou un port à marée a des grues, qui lèvent les **conteneurs** pleins, entiers, pendant que les dockers font le reste ; un port de pêche ou de plaisance n'en a pas : les conteneurs y restent à quai, et ceux d'un navire y sont ouverts à bord. La couche « Ports » et la liste où l'on choisit un port disent « sans grue » (2026-12-27, recommandations adoptées par défaut, révisables, [D-03](../../OPEN-PROBLEMS.md#d-03--logistique-automatisée)).
- **Embarquer et débarquer** : dans un port tenu, des unités montent à bord d'un navire arrêté, véhicules compris, et en descendent, sans engin de débarquement, au débit du port : élevé dans un port de commerce ou militaire, faible dans un port de pêche ou de plaisance (2026-12-25, recommandations adoptées par défaut, révisables, [D-03](../../OPEN-PROBLEMS.md#d-03--logistique-automatisée)).
- **Rapatriement** : les blessés de guerre à bord d'un navire à quai en outre-mer y restent, sans ordre (2026-12-25, recommandations adoptées par défaut, révisables, [A-18](../../OPEN-PROBLEMS.md#a-18--chaîne-sanitaire--blessures-et-usure)).
- **Pleins** : à l'arrêt dans un port tenu, un navire refait sans ordre son carburant, ses obus et sa soute d'aviation, aux dépôts du port (2026-12-25, recommandation adoptée par défaut, révisable, [G-01](../../OPEN-PROBLEMS.md#g-01--frontières-avec-les-zones-non-simulées)).
- Les colons débarquent par Brest, puis par tout port reconquis ([SYSTEMES.md](../systemes/SYSTEMES.md#colonisation)). Le joueur ne choisit pas le port : il montre où installer les colons, et leur navire prend le port repris le plus proche que la route relie à cet endroit (2026-12-25, [A-15](../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies)). Il en va de même outre-mer, pour les embarquer : le port le plus proche où il reste des réfugiés (2026-12-26, recommandation adoptée par défaut, révisable).
- Le **tirant d'eau** et la **longueur des quais** limitent les navires qui peuvent y accoster, comme la longueur de piste pour les avions. Un navire trop long, ou trop profond pour l'eau qu'il y a, n'est pas refusé : il reste **au mouillage**, et les chalands et canots du port font la navette, bien moins vite. Fret, embarquement, débarquement, pleins et colons vont tous à cette allure (2026-12-26, recommandation adoptée par défaut, révisable).
- **À quai, un navire n'est pas un refuge** : les zombies voient qu'il porte du monde et l'abordent par sa passerelle, là où l'on embarque ; chacun y mord un passager à pied par seconde, qui descend se changer à terre. Au mouillage, servi par les chalands, personne ne l'atteint. Un quai se tient donc avant d'y faire venir un régiment (2026-12-27, recommandations adoptées par défaut, révisables, [G-02](../../OPEN-PROBLEMS.md#g-02--les-zombies-et-la-mer)).
- La **marée** limite l'accès : dans un port à marée, un navire de fort tirant d'eau n'est à quai qu'à certaines heures. La mer descendue, il finit aux chalands ; son panneau dit jusqu'à quelle heure, et la liste des ports où l'envoyer dit d'avance ce qui l'y retiendrait. La couche **« Ports »** de la carte montre d'un coup d'œil l'eau de chacun à cette heure, et combien de réfugiés attendent dans ceux d'outre-mer (2026-12-26, recommandations adoptées par défaut, révisables).
- Les ports **de fleuve** sont à portée des navires de mer : Rouen et Port-Jérôme par la Seine, Donges et Nantes par la Loire, Blaye et Bordeaux par la Gironde, Bayonne par l'Adour, Arles par le Rhône, chacun selon la profondeur du chenal (2026-12-26, recommandations adoptées par défaut, révisables, [G-01](../../OPEN-PROBLEMS.md#g-01--frontières-avec-les-zones-non-simulées)).
- **Quatre sortes de ports**, reconnues à leur nom en attendant une source : le grand port et la base navale, assez profonds pour tous ; le **port à marée**, au fond d'un estuaire ou d'un bassin (Rochefort, Blaye, Honfleur, Caen-Ouistreham…) ; Dégrad-des-Cannes, port d'importation de la Guyane, dont le chenal s'envase ; le port de pêche ou de plaisance, pour les petits navires seulement (2026-12-26, recommandation adoptée par défaut, révisable ; profondeurs et longueurs réelles **à vérifier**).

## Prise de contrôle

- **Déminer** le port : tous les ports de métropole sont minés au début de la partie, sauf Brest et le port de la [FOB Ouessant](fob-ouessant.md) ([SYSTEMES.md](../systemes/SYSTEMES.md#état-initial-de-la-partie)). Le déminage revient aux [chasseurs de mines](../units/naval/chasseurs-de-mines.md).
- Y installer une **garnison de la brigade portuaire** : 100 pour un port de commerce ou militaire, 10 pour un port de pêche ou de plaisance. Sans elle, le port n'est pas utilisable. Ni le génie militaire ni le génie civil ne suffisent (exception à la règle commune, voir [LOCATIONS.md](LOCATIONS.md#règles-communes)).

## Données

- Emprise des ports et des quais : BD TOPO, OpenStreetMap en complément.
- Tirant d'eau admissible et cotes des chenaux : source à trouver. Une partie des données du SHOM est sous Licence Ouverte 2.0, mais pas toutes ([B-06](../../OPEN-PROBLEMS.md#b-06--licences-des-données)) ; à vérifier produit par produit.

## Décisions

- Les ports permettent une logistique navale.
- Un port reconquis est un port déminé et tenu par sa garnison.
- Des colons, désarmés, ne débarquent que dans un port **tenu et sans zombie** ; pour tout le reste, la garnison suffit. Un navire de colons attend au large que la brigade portuaire soit en place, et une alerte « colons en attente » le rappelle (2026-12-26, recommandation adoptée par défaut, révisable). En attendant les chasseurs de mines, le déminage n'est pas exigé (2026-12-25, recommandation adoptée par défaut, révisable).
- À la FOB Ouessant, le Port du Stiff est tenu dès le départ par un détachement du 519e GTM (2026-12-25, recommandation adoptée par défaut, révisable).
- Tirant d'eau, longueur des quais et marée limitent les navires qui peuvent y accoster ; les autres restent au mouillage, servis par des chalands (2026-12-26, recommandation adoptée par défaut, révisable).
- (abandonnée) Garnison du génie : 100 (commerce, militaire), 10 (pêche, plaisance).
- Seule la **brigade portuaire** tient un port et le fait fonctionner : garnison de 100 (commerce, militaire) ou de 10 (pêche, plaisance), de ses soldats seulement, qui ne comptent comme génie que pour les ports, base navale comprise (2026-11-29, [G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)). Un port mixte est un grand port dès qu'il a un quai de commerce ou militaire.
- Pas de grues ni de portiques à remettre en service : celles d'un port tenu marchent.

## Questions ouvertes

- Aucune pour l'instant.
