# Poches de survivants

Liste des rares poches isolées de survivants en métropole au début de la partie. Ce sont des objectifs de jeu, connus dès le début ([A-10](../../OPEN-PROBLEMS.md#a-10--population-civile), [SYSTEMES.md](../systemes/SYSTEMES.md#simulation-par-tiles)).

## Règles communes

- Chaque poche compte **moins de 1 000 personnes**.
- Les poches sont **rares** et **connues dès le début** de la partie.
- Une fois secourus, les survivants deviennent des [civils](../units/soutien/civils.md), au même titre que les colons.
- **Retranchée**, une poche vit sur le stock de son bâtiment : sa **durée de résistance**, c'est ce stock, divisé par ce que mangent et boivent ses survivants. La porte est close, et les zombies ne savent pas qu'il y a quelqu'un : ils n'y viennent pas.
- **Secourue** : n'importe quelle unité arrive à la porte, et le lieu est **tenu** (aucun zombie autour). Pas d'ordre propre : on envoie l'unité sur place, comme ailleurs.
- **Sortie** : le stock épuisé, ou leur bâtiment en feu, les survivants ouvrent d'eux-mêmes. Une alerte, **« survivants à bout de vivres »**, le dit un jour à l'avance.
- **Ouverte**, d'une façon ou de l'autre, une poche est **une colonie comme une autre**, dans son bâtiment : la mairie de la commune la nourrit si elle est reprise, les zombies y viennent, et sa chute est émergente (règles normales d'infection) ; on peut encore les sauver. Ce qui reste de leur stock est laissé devant la porte, dans un dépôt au sol.
- **Perdue** : leur bâtiment s'effondre, ou il n'y a plus personne.
- **Sur la carte**, sous le nom de la poche : combien ils sont et pour combien de temps ils ont des vivres, ou ce qu'ils sont devenus.
- **Une quinzaine** de poches en métropole, sur des sites plausibles (forts, îles, citadelles, prisons, bases militaires, monastères, phares), **dispersées** sur tout le territoire, dont plusieurs loin de la Bretagne.
- Chaque poche a une **durée de résistance** qualitative (courte, moyenne, longue) ; la liste est dans le scénario du mod `base`, posée avec l'éditeur de scénario.

## Liste

Une entrée par poche, sous la forme :

| Lieu | Commune (département) | Type de site | Effectif | Ressources sur place | Notes |
|---|---|---|---|---|---|
| Mont-Saint-Michel | Le Mont-Saint-Michel (Manche) | Île fortifiée, abbaye | moyen | moyennes | Isolé par la marée ; résistance **longue** |
| Château de Chambord | Chambord (Loir-et-Cher) | Château, domaine clos de murs | faible | faibles | Pas de remparts ; résistance **courte** |
| Cité de Carcassonne | Carcassonne (Aude) | Cité médiévale fortifiée, château comtal | moyen | moyennes | Double enceinte ; résistance **longue** |
| Citadelle de Lille | Lille (Nord) | Citadelle de Vauban, siège militaire en service | moyen | élevées | Armes et murs ; résistance **longue** |
| Citadelle de Bitche | Bitche (Moselle) | Citadelle sur son rocher | moyen | moyennes | Camp militaire voisin ; résistance **longue** |
| Château du Haut-Kœnigsbourg | Orschwiller (Bas-Rhin) | Château fort sur un éperon | faible | faibles | Un seul accès ; résistance **moyenne** |
| Citadelle de Besançon | Besançon (Doubs) | Citadelle de Vauban, sur un mont dans la boucle du Doubs | moyen | moyennes | Résistance **longue** |
| Monastère de la Grande Chartreuse | Saint-Pierre-de-Chartreuse (Isère) | Monastère clos, au fond d'un vallon | faible | moyennes | Autarcique ; résistance **longue** |
| Abbaye de Lérins | Cannes, île Saint-Honorat (Alpes-Maritimes) | Île monastique | faible | moyennes | Accès par bateau seul ; vigne et potager ; résistance **longue** |
| Citadelle de Bonifacio | Bonifacio (Corse-du-Sud) | Ville haute fortifiée, sur une falaise | moyen | moyennes | Ancienne caserne ; résistance **longue** |
| Centre pénitentiaire de Moulins-Yzeure | Yzeure (Allier) | Prison de haute sécurité | moyen | moyennes | Détenus et personnel mêlés ; résistance **moyenne** |
| Citadelle de Saint-Martin-de-Ré | Saint-Martin-de-Ré (Charente-Maritime) | Citadelle de Vauban, maison centrale en service | moyen | moyennes | Île reliée par un pont ; résistance **moyenne** |
| Citadelle de Mont-Louis | Mont-Louis (Pyrénées-Orientales) | Citadelle de Vauban, en montagne | moyen | moyennes | Centre d'entraînement commando ; résistance **longue** |
| Citadelle du Palais | Le Palais, Belle-Île-en-Mer (Morbihan) | Citadelle de Vauban, sur une île | faible | moyennes | À portée de la FOB Ouessant par la mer ; résistance **moyenne** |
| Château de Vincennes | Vincennes (Val-de-Marne) | Donjon et enceinte, emprise militaire en service | moyen | faibles | Au contact de Paris ; résistance **courte** |

Effectifs, ressources et durées de résistance : recommandation adoptée par défaut, révisable ; quantités dans le scénario du mod `base`.

## Décisions

- Stock dans le bâtiment de la poche ; à la sortie, civils simulés, sans retrait d'office (2026-11-27, recommandation adoptée par défaut, révisable).
- Une quinzaine de poches, dispersées, sur des sites plausibles ; simulées comme des colonies ; durée de résistance qualitative ; liste dans le scénario du mod `base` (2026-11-27, recommandation adoptée par défaut, révisable).
- **Toute unité** peut secourir une poche ; les [forces spéciales](../units/infanterie/forces-speciales.md) y sont orientées, sans exclusivité (2026-11-29, [G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)).
- Les quantités (stocks, effectifs) sont dans le mod `base`, fixées en tests de jeu ([D-06](../../OPEN-PROBLEMS.md#d-06--équilibrage)).
- (2026-11-29) Trois premières poches : **Mont-Saint-Michel**, **château de Chambord**, **Cité de Carcassonne** (le « château de Carcassonne » : la Cité et son château comtal). Effectif, ressources et résistance de chacune : recommandation adoptée par défaut, révisable.
- (2026-12-03) Les poches se posent avec l'**éditeur de scénario** ([G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)), **après les constructions**, **sur un bâtiment** de la BD TOPO : son identifiant porte le stock de la poche.
- (2026-12-03) Les poches sont **retirées de la chaîne de données** (qui ignore les mods) : le serveur les envoie au client au handshake, d'après le scénario, comme la FOB Ouessant ([C-02](../../OPEN-PROBLEMS.md#c-02--niveaux-de-vue)).
- (2026-12-25, recommandations adoptées par défaut, révisables) Une poche fermée est **ignorée des zombies** et tient tant que dure son stock ; elle s'ouvre à la première unité qui atteint sa porte dans un lieu tenu, ou d'elle-même quand le stock est épuisé ou que le bâtiment brûle ([A-10](../../OPEN-PROBLEMS.md#a-10--population-civile)).
- (2026-12-27, choix de l'utilisateur) Les **douze autres poches** sont celles de la liste : une par grande région, la plupart loin de la Bretagne.
