# Engins de débarquement (EDA-R, EDA-S, CTM)

## Identité

- Catégorie : naval — Contrôle : [A]
- Rôle : transport des troupes et véhicules du navire amphibie jusqu'à la plage.

## Versions

- EDA-R (engin de débarquement amphibie rapide).
- EDA-S (engin de débarquement amphibie standard).
- CTM (chaland de transport de matériel).
- Dans la force d'invasion : 4 EDA-R, 14 EDA-S (commande complète, notifiée en 2019 : huit pour la flottille amphibie de Toulon, six pour l'outre-mer et Djibouti, tous rassemblés pour la reconquête, [Janes](https://www.janes.com/defence-intelligence-insights/defence-news/france-orders-new-eda-s-landing-craft)) et 5 CTM gardés pour la reconquête (hypothèse).

## Postes

Chaque occupant est un soldat individuel, commandable une fois descendu (à bord, ni vu ni commandable : [SYSTEMES](../../systemes/SYSTEMES.md#véhicules)).

- Pilote.
- Équipage de pont.
- Cargaison : véhicules (deux par EDA-R ou EDA-S, un par CTM) et infanterie.

## Ordres possibles

- **Navette** (ordre permanent, 2026-12-15) : clic droit sur le navire à vider, puis un clic sur la grève ; l'engin enchaîne chargements et débarquements jusqu'à l'avoir vidé. Elle se commande aussi **depuis le navire** (2026-12-16) : navire choisi, Navette, clic sur la grève.
- **Rembarquement** (2026-12-26) : des unités à terre choisies, clic droit sur un navire au mouillage, puis un clic sur la grève ; ses engins viennent les y prendre et les portent à bord.
- **Reprendre des stocks** (2026-12-26) : clic droit sur un dépôt laissé sur une grève ; ils le portent aux cales du navire qu'ils servent, ou du plus proche.
- Rejoindre un point (une grève découverte : il s'y échoue), débarquer.

## Armement

- Mitrailleuses (12,7×99 mm).

## Équipement

- Rampe de débarquement.

## Besoins logistiques

- Carburant : F-76 — consommation : moyenne.
- Munitions : 12,7×99 mm.
- Maintenance : moyenne.

## Mobilité

- Plage, faible tirant d'eau.

## Interactions

- Embarqué sur [PHA Mistral](pha-mistral.md), au radier ; les autres traversent sur les rouliers et sont mis à l'eau sur place.
- Vide les PHA et les navires civils réquisitionnés, bord à bord, et les remplit depuis une grève.
- Débarque : chars, véhicules, infanterie.

## Face aux zombies

- Moment le plus dangereux du débarquement : troupes groupées, exposées, sans protection.
- **Échoué**, l'engin n'est plus un refuge : les zombies voient de loin qu'il porte du monde, et au contact de sa coque ils mordent ses passagers **à pied**, un par zombie et par seconde. Un mordu descend sur la grève, où il se change. Ceux qui sont dans un véhicule à bord sont à l'abri, comme l'équipage de l'engin (2026-12-27, recommandation adoptée par défaut, révisable). À flot, personne ne l'atteint.

## Décisions

- Débarquement uniquement sur les plages, et seulement quand la marée et l'état de la mer le permettent (météo réelle, marées calculées, annuaire en jeu). Voir [SYSTEMES.md](../../systemes/SYSTEMES.md#météo-et-marées).
- (2026-12-08, opération Roscanvel) Premier engin simulé : l'**EDA-R**, mis à l'eau par un [PHA](pha-mistral.md) ; il porte des véhicules (dont le [VBCI](../vehicules-legers/vbci.md)) et des fantassins, s'échoue sur l'**estran** et les débarque.
- (2026-12-08, recommandation adoptée par défaut, révisable) L'EDA-R passe à flot sur l'estran couvert tant que l'eau dépasse son tirant d'eau, puis s'échoue ; ses véhicules ne débarquent que sur une case **découverte** ou la terre ferme ; échoué, il est atteignable par les zombies ([G-02](../../../OPEN-PROBLEMS.md#g-02--les-zombies-et-la-mer)).
- (2026-12-11, recommandation adoptée) Envoyé sur un point encore **dans l'eau**, l'EDA-R s'y arrête **à flot** : il ne file pas jusqu'au sable. Pour l'échouer, le joueur vise la **grève découverte** ; il s'échoue en touchant le fond avant le point.
- (2026-12-11, recommandation adoptée ; scénario supprimé le 2026-12-28) Dans le scénario `roscanvel`, deux véhicules par EDA-R : le second portait un VBCI et un [camion logistique](../vehicules-legers/camions-logistiques.md) (GBC 180), qui portait le fret largué jusqu'à la mairie et au chantier de la FOB.
- (2026-12-15) **EDA-S** et **CTM** simulés comme l'EDA-R ; **navette** entre un navire (PHA ou transport civil réquisitionné) et une grève : formations entières, dans l'ordre de l'organigramme, puis stocks ; il attend quand la grève est encombrée ou couverte ([D-03](../../../OPEN-PROBLEMS.md#d-03--logistique-automatisée)).
- (2026-12-15, recommandation adoptée par défaut ; **révisée** le 2026-12-26) Les véhicules sont comptés, deux par EDA-R ou EDA-S, un par CTM, et **pesés** : ensemble, ils ne dépassent pas la charge de l'engin. Chacun porte un char Leclerc, mais seul, ou avec un véhicule léger s'il reste de la charge.
- (2026-12-16, demande de l'utilisateur ; détail : recommandations adoptées par défaut, révisables) La navette se commande aussi depuis le **navire à vider** : ses engins se mettent à l'eau et chacun la fait, avec ceux qui la font déjà et ceux qui attendent à moins de 2 km, plus près de lui que de tout autre navire. Débarquer un navire qui n'a plus d'engin à bord la commence. Un point en pleine mer, sans terre à un kilomètre, est refusé. Une barre de progression suit chaque chargement et chaque débarquement ([D-04](../../../OPEN-PROBLEMS.md#d-04--alertes-et-information)).
- (2026-12-25, recommandation adoptée par défaut, révisable) **Carburant** : à bord ou bord à bord d'un navire, l'engin y fait son plein sans ordre, tant que ce navire n'est pas lui-même à court ; à sec, il s'arrête où il est ([G-01](../../../OPEN-PROBLEMS.md#g-01--frontières-avec-les-zones-non-simulées)).
- (2026-12-26, recommandation adoptée par défaut, révisable) **Mer forte** : au-delà d'une hauteur de vagues propre à chaque engin (plus faible pour le CTM), rien ne débarque sur la grève : il garde son ordre et attend. En navette, il attend bord à bord du navire ; déjà parti, il va au bout ([A-11](../../../OPEN-PROBLEMS.md#a-11--météo-et-marées)).
- (2026-12-26, recommandations adoptées par défaut, révisables) Les mitrailleuses de l'**EDA-R** et de l'**EDA-S** couvrent la grève sans ordre, chacune de son bord ([D-02](../../../OPEN-PROBLEMS.md#d-02--ia-des-unités-amies)). Le CTM n'en a pas.
- (2026-12-26, recommandations adoptées par défaut, révisables) **Rembarquement** : la navette marche aussi de la grève au navire. L'engin échoué appelle des formations entières déjà arrivées, dans l'ordre de l'organigramme, tant que le navire a de la place ; les traînards attendent le suivant. Quand plus personne n'attend, il rentre au radier ([D-03](../../../OPEN-PROBLEMS.md#d-03--logistique-automatisée)).
- (2026-12-26, recommandations adoptées par défaut, révisables) **Reprise des stocks** : échoué au plus près du dépôt, l'engin charge une part de chaque ressource, à concurrence de sa charge, et recommence jusqu'à le vider. Trop loin de la rampe, il attend que la mer monte. Les palettes partent aussi ; un conteneur plein reste à terre, faute de grue, et celui que porte le navire est ouvert à bord avant que ses palettes débarquent (2026-12-27).
- (2026-12-26, recommandation adoptée par défaut, révisable) **Plage en pente douce** : l'engin s'échoue loin du sable sec ; on gagne la terre, ou la rampe, **à gué**, ce qui prend le temps d'y marcher. Un chenal plus creux devant la rampe l'interdit : l'engin attend alors que la mer baisse.
