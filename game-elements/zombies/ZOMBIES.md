# Zombies

Comportement des zombies, tel que décidé jusqu'ici. Document à compléter.

----

## Infection

- **Exposition** : tout contact entre un zombie et un humain.
- **10 secondes** séparent l'exposition de la zombification. Exception : un soldat mordu monté à bord d'un véhicule ne se change qu'une fois redescendu ([SYSTEMES](../systemes/SYSTEMES.md#véhicules)). Beta 1 : un véhicule fermé n'est pas mordu ; les zombies l'entourent sans effet. Les occupants d'un véhicule **ouvert** (VPS, VT4, fardier, quad, moto, véhicules civils) sont mordus à l'arrêt comme à pied (2026-12-14) : les passagers, puis l'équipage, qui se change autour du véhicule (2026-12-25).
- Un soldat ou un civil exposé est donc perdu : aucun soin n'est possible.
- Un humain à l'intérieur d'un véhicule blindé fermé est à l'abri de tout contact (mais pas des effets d'une explosion, bombes comprises, 2026-12-19).
- Un humain mort **sans contact** avec un zombie (blessure, accident, maladie) **ne se relève pas** ([A-18](../../OPEN-PROBLEMS.md#a-18--chaîne-sanitaire--blessures-et-usure)).

## Perception

- Chaque zombie a un **rayon de détection** (sons).
- Chaque zombie a un **angle de vue** et une **distance de vue maximale**. Elle est d'environ **400 m en ville** et va jusqu'à **800 m en terrain découvert** ; elle est **fixée par tile**, selon la part de bâti de la tile, calculée à la préparation de la carte (une ville : un cinquième du sol bâti ; entre les deux, en proportion) ; elle reste toujours inférieure à la largeur de la couronne de tiles actives, environ 1 km ([A-01](../../OPEN-PROBLEMS.md#a-01--nombre-de-zombies--simulation-par-tiles)). En ville, les bâtiments coupent la plupart des vues bien avant. Le coût de la recherche ne dépend plus de la distance (P-02) ; le surcoût vient des zombies qui ne dorment plus et de ceux qui courent plus tôt.
- **Météo et nuit** : pluie, brouillard et nuit réduisent leur distance de vue (moins par une nuit de pleine lune) ; leur ouïe est inchangée. Les éclairages de périmètre et les obus éclairants les attirent comme un bruit ; les lumières des communes alimentées, non. Le seuil de veille profonde reste calculé sur la vue de base (révisable) ([A-11](../../OPEN-PROBLEMS.md#a-11--météo-et-marées)).
- Le bruit attire les zombies : par exemple, les tirs d'une batterie d'artillerie attirent les hordes vers elle. Le **rotor d'un hélicoptère en vol** aussi : un poser se prépare ; le **moteur d'un véhicule en marche** (2026-12-01, portées à régler en tests de jeu) ; et les **réacteurs d'un avion**, en vol et au roulage (2026-12-04), de plus loin quand il décolle ou se pose (2026-12-27) ; une **explosion**, d'une portée au catalogue de chaque arme, nucléaire comprise (2026-12-19).
- **Portée du bruit des armes légères** (2026-12-06, essais sur les vraies tiles de Brest) : gardée telle quelle, déjà en deçà de la portée réelle d'un tir. Un groupe de combat isolé qui tient sa position tient à la densité d'une campagne (il abat les zombies attirés et dégage la zone). En centre-ville, il est submergé en moins d'une minute, et il l'est encore avec un bruit trois fois plus court : la foule attirée le voit en arrivant et relaie l'alerte. C'est **voulu**. En ville, la parade est dans les moyens (véhicules, constructions) et dans le repli, pas dans un bruit atténué. Retenir le feu sur les errants n'y change rien : en ville, le groupe est vu dès les premières secondes.
- **Bruit propre à chaque arme** (2026-12-10) : l'arme silencieuse des [forces spéciales](../units/infanterie/forces-speciales.md) s'entend bien moins loin, l'Hécate II du [tireur d'élite](../units/infanterie/tireur-elite.md) bien plus loin (catalogue du mod `base`).
- Un humain dans un bâtiment est **perçu** : vu par les fenêtres, entendu quand il tire. Pour les zombies, un bâtiment occupé est **un seul point, à sa porte**, qui porte le nombre de ses tireurs ; ses occupants n'y sont pas des points séparés ([A-15](../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies), [B-02](../../OPEN-PROBLEMS.md#b-02--génération-des-bâtiments)).
- Les **tirs par les fenêtres** font du bruit comme des tirs dehors, **avec la même portée** (le bâtiment ne l'atténue pas) : ils alimentent le champ « bruits » et attirent les zombies.
- La **fumée** de l'incinération des corps attire aussi les zombies, d'autant plus loin que le vent et la météo la portent (jusqu'à deux fois plus loin sous le vent, rien contre lui, 2026-12-24) ; elle attire aussi ceux des tiles inertes voisines ([A-16](../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)).
- Les drones n'attirent pas les zombies ([Spy'Ranger](../units/aerien/spyranger.md) compris).
- Un zombie perd la trace d'une cible dès qu'elle sort de ses zones de détection (ouïe et vue), à la fréquence de perception près. Il ne s'arrête pas pour autant : voir *Dernière position connue*.
- **Propagation de l'alerte** : un zombie qui poursuit une cible la transmet à ses voisins proches, qui la transmettent à leur tour. L'alerte traverse ainsi une foule de proche en proche, comme une onde. L'alerte passe d'un zombie à ses voisins **à chaque tick** (environ 20 fois par seconde) : une vague porte ainsi jusqu'à environ 150 m d'une source pendant la fraîcheur de l'alerte (P-02 : à la fréquence de perception, elle ne porterait plus qu'à environ 36 m). Elle passe d'une tile à l'autre comme à l'intérieur d'une tile : la frontière ne l'arrête pas (2026-12-06).
- Un zombie qui suit une alerte transmise ne perçoit pas lui-même la cible. Il la perd **dès que la source la perd** : quand plus aucun zombie ne la perçoit directement. Une alerte relayée reste valable **3 secondes** après la dernière observation directe.
- **Fréquence de perception** : environ 4 fois par seconde pour un zombie actif (en poursuite, attiré, suivant une alerte). Un zombie perd donc une cible jusqu'à un quart de seconde après sa sortie du champ.
- **Mise en veille** : un zombie sans stimulus (errance) est simulé à fréquence réduite, avec les mêmes règles : il perçoit environ une fois par seconde et se déplace par pas plus longs. Il se réveille dès qu'un stimulus apparaît ([A-03](../../OPEN-PROBLEMS.md#a-03--unités-dispersées-sur-tout-le-territoire)).
- **Veille profonde** : un zombie qui erre, plus loin de tout humain que sa distance de vue, ne se déplace plus qu'une fois par seconde, d'un pas aussi long qu'une seconde de marche. Il repasse en veille normale dès qu'un humain approche. Cela se juge par maille de 250 m. La caméra d'un joueur ne le réveille pas (2026-12-27) : la simulation ne dépend jamais de ce que l'on regarde ; à l'écran, il marche comme les autres.
- **Dernière position connue** : après avoir perdu une trace, qu'il ait perçu la cible lui-même ou suivi une alerte, un zombie continue vers la dernière position connue de sa cible pendant **environ une minute**, puis reprend son errance. Un nouveau stimulus l'en détourne.

## Déplacement

- Les zombies **courent** et donnent toujours tout ce qu'ils ont. Un soldat valide qu'ils poursuivent court plus vite qu'eux (2027-01-01, [D-02](../../OPEN-PROBLEMS.md#d-02--ia-des-unités-amies)), mais lui se fatigue.
- Ils **entrent dans les bâtiments** qui contiennent des humains, et seulement ceux-là, par leur porte ; ils en sortent aussitôt qu'il n'y en a plus. Un bâtiment est un contenant : l'intérieur n'est pas simulé, et un combat à l'intérieur est auto-résolu chaque seconde : les occupants tirent d'abord, puis chaque zombie déjà entré expose un humain avec une chance faible par seconde ; un humain exposé devient zombie au bout de 10 s, comme dehors, et entre aussitôt s'il reste des humains ([B-02](../../OPEN-PROBLEMS.md#b-02--génération-des-bâtiments)).
- **Loin des humains**, là où ils ne sont pas simulés un par un, ils avancent aussi vers les bruits et les fumées, de proche en proche : une petite part d'entre eux fait un kilomètre par minute. Une source qui dure (artillerie, incinérateur, base bruyante) finit par attirer du monde de loin ; une fois le calme revenu, plus personne ne vient (2026-12-24, [A-01](../../OPEN-PROBLEMS.md#a-01--nombre-de-zombies--simulation-par-tiles)).
- **Aucun épuisement** : ils sont en permanence à 100 % de leurs capacités. L'usure du corps (pieds usés à force de courir, etc.) n'est pas simulée.
- Ils franchissent les cours d'eau **en marchant au fond** : l'eau douce ne constitue pas une protection. Ils ne franchissent pas les **frontières terrestres**, et aucun zombie n'entre des pays voisins ([G-01](../../OPEN-PROBLEMS.md#g-01--frontières-avec-les-zones-non-simulées)). Ils ne vont **pas en mer** au-delà de l'estran ; sur l'estran couvert par la marée, ils marchent au fond : l'outre-mer et les navires au mouillage sont des refuges ; un navire à quai reste atteignable depuis le quai ([G-02](../../OPEN-PROBLEMS.md#g-02--les-zombies-et-la-mer)).
- Sous l'eau, ils ne peuvent pas attaquer un bateau ni un véhicule qui traverse un gué. Sur un pont du génie, ils passent comme les humains.
- Ils se marchent dessus : en s'entassant, ils franchissent les obstacles (murs, fossés, barbelés). Les corps des zombies abattus au pied d'un obstacle servent de rampe aux suivants, tant qu'ils ne sont pas évacués. Plus l'obstacle est haut, plus il en faut : quatre fois plus pour une hauteur double. Les barbelés et les chevaux de frise les ralentissent sans les arrêter. Le nombre de zombies par case est exact partout : une case pleine n'accepte plus personne (réservation des places, [A-05](../../OPEN-PROBLEMS.md#a-05--entassement-et-franchissement-dobstacles)).
- **Chemin** : un zombie qui a une cible descend un **flow field**, une carte des distances à pied calculée pour toute la tile, à cases de 2 m ([P-03](https://github.com/labatailledefrance/prototypes/blob/main/p03-flow-fields/README.md)). Il contourne les îlots et longe les rues sans raser les façades. Sous 15 m de sa cible, il va droit sur elle. Son pas mêle la pente du champ et un **écart individuel** (une vingtaine de degrés au plus, réorienté de temps en temps ; poids au catalogue), pour que la foule s'étale au lieu d'avancer en colonne (P-24, révisable). Les champs ne couvrent que les tiles actives et leur couronne.
- **Limite de la simulation** : un zombie sans cible (errance) ne quitte pas la zone simulée vers une tile inerte ; il fait demi-tour. Un zombie qui poursuit une cible la suit partout ([A-01](../../OPEN-PROBLEMS.md#a-01--nombre-de-zombies--simulation-par-tiles), [P-04](https://github.com/labatailledefrance/prototypes/blob/main/p04-activation/README.md)).
- **Obstacles** : dans le calcul du chemin, chaque obstacle a un coût de franchissement qui lui est propre (barbelés faible, mur, gravats d'un bâtiment effondré et arbres abattus par un souffle élevés). La foule contourne un obstacle quand le détour est court, et l'attaque en s'entassant quand il est long. Un zombie en errance ne s'y attaque pas.

## Mort

- Un zombie ne meurt que d'une destruction de la **tête** (tir, explosion, feu…).
- Un zombie abattu laisse un **corps**, qu'il faut évacuer et traiter ([A-16](../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)). Un corps n'est pas contagieux : il ne transmet pas la zombification, seulement des maladies (A-17).
- **Souffle** d'une explosion : il tue les zombies là où la surpression dépasse leur **seuil létal**, près du point d'impact d'une bombe, d'un obus, d'une roquette ou d'un missile ; une explosion nucléaire aérienne les laisse debout (2026-12-19, [G-05](../../OPEN-PROBLEMS.md#g-05--effets-des-armes-nucléaires)) ; les **éclats** d'une bombe ou d'un obus ont une chance de leur toucher la tête, de moins en moins loin de l'impact (2026-12-20) ; le bruit de l'explosion attire ceux de loin.
- L'écrasement (par un véhicule, par exemple) ne compte pas comme une destruction de la tête : un zombie écrasé reste actif.
- Les zombies ne peuvent pas arrêter un [train](../units/vehicules-lourds/trains.md), même en s'entassant sur la voie, ni monter dans ses wagons.

## Dégâts aux structures

- Les zombies endommagent les structures et les constructions (coups, masse), mais **seulement en présence d'humains** : sans humain, ils ne les attaquent pas ([A-01](../../OPEN-PROBLEMS.md#a-01--nombre-de-zombies--simulation-par-tiles)).

## Feu

- **Arme nucléaire** : la boule de feu ne touche pas le sol (2026-12-17) ; le rayonnement thermique enflamme ceux qui voient l'explosion, là où la fluence suffit (pas derrière une crête ni dans un bâtiment) ; le souffle les laisse debout : au sol, sa surpression reste sous leur seuil létal (2026-12-19). En beta 1 (2026-12-18) : au tick de l'explosion, sans ligne de vue pour l'instant ; dans une tile inerte, ceux qui s'enflamment meurent d'emblée et laissent leur corps, sans activer la tile ([G-05](../../OPEN-PROBLEMS.md#g-05--effets-des-armes-nucléaires)).
- Un zombie en feu continue d'avancer et propage l'incendie, jusqu'à ce que le feu détruise sa tête et le tue.
- (2026-12-01, beta 1) Un zombie s'**enflamme** dans une case en feu, ou touché par le lance-flammes ou une grenade incendiaire, qui ne l'abattent pas (2026-12-10) ; il continue d'avancer, sans rien sentir, et allume la végétation des cases où il passe ; il meurt quand le feu a détruit sa tête, au bout de quelques minutes (durée du type de zombie, dans le mod `base`).
- La **fumée** d'un incendie attire les zombies, comme un bruit : ils y vont, et beaucoup s'y enflamment. Ceux qui sont dedans y voient moins loin, mais elle ne leur fait rien d'autre (2026-12-26).

## Comportement de horde

- **Hordes émergentes** : une horde n'est pas un objet du jeu. C'est simplement un ensemble de zombies voisins qui se transmettent l'alerte (voir *Perception*). Pas de meneur, pas de périmètre à calculer, rien à maintenir quand une horde se divise ou fusionne.
- Les zombies d'une horde suivent le flow field de leur cible ([A-07](../../OPEN-PROBLEMS.md#a-07--recherche-de-chemin)). Chaque tile active (et sa couronne) a deux champs, partagés par tous ses zombies :
  - **proies** : vers les humains observés par au moins un zombie depuis moins d'une minute, à la position où ils ont été vus. C'est la règle de la dernière position connue : la horde suit ce qu'elle sait, pas la vérité. Un zombie va vers l'humain observé le plus proche à pied. Recalculé une fois par seconde ;
  - **bruits** : vers les bruits (tirs, y compris par les fenêtres d'un bâtiment ; rotor d'un hélicoptère en vol, moteur d'un véhicule en marche, réacteurs d'un avion en vol ou au roulage, explosions) et les fumées ; recalculé quand ils changent.

## Hors simulation

- Les animaux ne sont pas simulés.
