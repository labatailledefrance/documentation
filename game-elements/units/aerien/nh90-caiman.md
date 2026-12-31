# NH90 Caïman

## Identité

- Catégorie : aérien — Contrôle : [A]
- Rôle : hélicoptère de transport tactique (version terrestre) ; lutte anti-sous-marine et sauvetage (version marine).

## Versions

- NH90 TTH Caïman (armée de Terre).
- NH90 NFH Caïman Marine.

## Postes

Équipage individuel, non commandable à bord, mais pouvant survivre à un crash.

- Pilote, copilote.
- Mécanicien navigant / tireur de sabord.
- Passagers : environ 20 soldats, qui redeviennent commandables une fois débarqués.

## Ordres possibles

- **Aller se poser** au plus près d'un point : sur une zone dégagée assez large pour le rotor ; à défaut, vol stationnaire bas, au treuil.
- **Se poser sur un [PHA](../naval/pha-mistral.md)** : clic droit sur le navire ; il s'y ravitaille.
- **Vol stationnaire** (tenir, en vol).
- **Se tenir au-dessus d'un bâtiment** : clic droit dessus ; on y entre et on en sort par le toit, au treuil.
- **Débarquer** ses passagers, posé, ou un par un au treuil.
- **Héliportage** (ordre Navette) : le navire à vider, puis un point à terre ; il y dépose par rotations ses formations à pied.
- **Rembarquement** : choisi avec des unités à terre, clic droit sur un navire à pont d'envol, puis un point à terre ; il les y prend par rotations et les dépose sur le pont.
- **Emporter un véhicule léger** sous élingue : clic droit sur l'appareil posé, le véhicule choisi.
- Trajet par waypoints, avec point de poser.
- Patrouille stationnaire (cercle, huit, hippodrome).

## Armement

- Mitrailleuses de sabord (7,62×51 mm OTAN ou 12,7×99 mm ; en jeu, 7,62×51 mm OTAN).
- Version marine : torpilles MU90.

## Équipement

- Treuil, élingue pour charge suspendue.
- Contre-mesures.

## Besoins logistiques

- Carburant : F-34 (F-44 s'il est embarqué) — consommation : élevée.
- Munitions : 7,62×51 mm OTAN ou 12,7×99 mm ; MU90 (version marine).
- Maintenance : exigeante.

## Mobilité

- Peut transporter un véhicule léger en charge suspendue.

## Interactions

- Transporte : infanterie, matériel, blessés.
- Embarqué sur [PHA Mistral](../naval/pha-mistral.md) et frégates (version marine).

## Face aux zombies

- Permet d'éviter les routes infestées. Posé, l'appareil est pour l'instant un refuge ; ce qui impose de sécuriser la zone de poser, c'est le **débarquement** et le **rotor**, qui attire les zombies vers elle.

## Décisions

Recommandations adoptées par défaut, révisables (2026-12-01, premier aéronef de la beta 1) :

- **Aller se poser** : il monte à sa hauteur de croisière, vole en ligne droite au-dessus du point, s'y pose sur la **zone dégagée la plus proche** (assez large pour le rotor, sans eau ni bâti, à l'écart des autres aéronefs, à faible distance du point ; hors de l'estran si une place au sec est à portée, 2026-12-26) ; sans zone dégagée, **vol stationnaire** au-dessus (bas, au treuil, depuis le 2026-12-26). Posé, l'ordre est rempli : il tient. Avec des waypoints, il survole les points et se pose au dernier (2026-12-26).
- **Transport** : les soldats à qui l'on ordonne d'**embarquer** (clic droit sur l'appareil posé) le rejoignent puis montent à bord ; **débarquer**, posé, fait descendre tous les passagers à côté de lui, ou à bord du navire s'il est sur son pont (2026-12-15). Règles communes des véhicules : [SYSTEMES](../../systemes/SYSTEMES.md#véhicules).
- **Carburant** : consommé en vol, vol stationnaire compris ; posé à portée d'un **dépôt** qui a du F-34, il fait le plein seul, sans ordre. **Panne sèche** en vol : il descend en autorotation là où il est ; sur terre, il reste au sol, à sec ; en mer, il est perdu avec ses passagers.
- **Bruit** : en vol, son rotor attire les zombies, comme un tir ([ZOMBIES](../../zombies/ZOMBIES.md)).
- **Équipage** : pas encore simulé en individus (survie au crash, voir *Postes*) ; il le sera avec les crashs.
- **Scénario officiel** : une patrouille de NH90 TTH à la [FOB Ouessant](../../locations/fob-ouessant.md), d'autres sur les PHA, des NH90 NFH sur les frégates, un à La Réunion (2026-12-28).

Décisions du 2026-12-15 (demande de l'utilisateur ; détail : recommandations adoptées par défaut, révisables) :

- **Mitrailleuses de sabord** : deux, de 7,62 mm, une à chaque porte, portes ouvertes. L'équipage tire **seul, sans ordre**, en vol comme posé, chacun dans le **secteur de son bord** : en patrouille, l'hélicoptère tire du côté qu'il présente. En vol, il tire par-dessus le bâti, et aussi sur les zombies qui errent, que le rotor a déjà réveillés. Les munitions se refont au dépôt à portée ou sur le pont d'un PHA ; à court en patrouille, il rentre seul au plus proche dépôt tenu, ou pont, qui en a ; s'il n'y en a nulle part, il continue.
- **Appui** : armé, il **active les tiles** autour de lui en vol stationnaire et en patrouille, pour y trouver des cibles ; en transit, non.

Décisions du 2026-12-26 (recommandations adoptées par défaut, révisables) :

- **Treuil** : il en descend vite à la corde lisse, on y remonte lentement au câble, un par un. Au treuil, il reste en l'air et brûle du carburant ; à sa réserve, il se replie.
- **Élingue** : un seul véhicule léger, accroché posé. Règles communes : [D-03](../../../OPEN-PROBLEMS.md#d-03--logistique-automatisée).
- **Version marine** : le NH90 NFH est en jeu, sur le pont d'une [FREMM](../naval/fremm.md) et en usine. Il transporte, treuille et élingue comme la version terrestre, avec moins de places (sa console de mission reste à bord) ; ni sonar ni torpilles, sans objet contre des zombies.
- **Héliportage** : par rotations entre un [PHA](../naval/pha-mistral.md) et la terre, il en dépose les formations à pied, ou les en rapporte ([D-03](../../../OPEN-PROBLEMS.md#d-03--logistique-automatisée)). Au départ, des NH90 sont sur le pont du Tonnerre et du Dixmude ([G-06](../../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)).

Décisions du 2026-12-14 :

- **Pas d'ordre « Évacuation sanitaire »** : on évacue un blessé avec les ordres communs (le faire **embarquer** dans l'appareil posé, **aller se poser** près d'un hôpital, **débarquer**) ; il est opéré dans le rayon d'un hôpital qui a un lit libre ([A-18](../../../OPEN-PROBLEMS.md#a-18--chaîne-sanitaire--blessures-et-usure)).
- **Contre-mesures** : **aucun effet en jeu** dans la beta 1 ([UNITS](../UNITS.md#équipements-sans-effet-en-beta-1)).

## Questions ouvertes

- Un hélicoptère posé peut-il être **envahi** par les zombies (passagers et équipage exposés) ? Pour l'instant, ils l'ignorent : posé, c'est un refuge. Même question pour les cabines des camions ([A-04](../../../OPEN-PROBLEMS.md#a-04--combat-et-blessures)).
