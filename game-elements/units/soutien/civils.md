# Civils

## Identité

- Catégorie : soutien — Contrôle : [O]
- Rôle : colons débarqués de l'outre-mer, et survivants des rares poches secourues ; main-d'œuvre, ressources humaines, enjeu moral.

## Armement

- Aucun, ou armes civiles (fusils de chasse, armes de fortune).

## Équipement

- Aucun, sauf ce qui leur est fourni.

## Besoins logistiques

- Vivres et eau potable.
- Santé : matériel médical, médicaments.
- Logement et protection : un colon logé par 35 m² de plancher ([SYSTEMES.md](../../systemes/SYSTEMES.md#colonisation)).
- Toutes leurs ressources sont livrées au dépôt de la [mairie](../../locations/mairies.md) de leur commune, où chaque bâtiment puise directement.

## Interactions

- Peuvent devenir [ouvriers](equipes-genie-civil.md) ou [miliciens](milices.md) : la **mobilisation**, un ordre donné depuis la fiche de leur logement.
- Débarqués par navire à Brest, puis dans tout port reconquis ; installés n'importe où sur le territoire reconquis ([SYSTEMES.md](../../systemes/SYSTEMES.md#colonisation)).
- Un seul ordre, donné à leur navire : installer ses colons autour d'un point. Ils débarquent au port repris le plus proche et se logent seuls.
- Avant : des réfugiés de l'outre-mer, simplement comptés. Un navire aménagé pour eux va les chercher, en navette s'il est vide ([A-15](../../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies)).

## Face aux zombies

- Très vulnérables : un logement habité attire les zombies, et chaque colon mordu se relève devant sa porte.
- Les sacrifier (servir d'appât, abandonner une zone) peut faire gagner du temps, mais avec un coût réel : main-d'œuvre perdue, moral des unités proches, nouveaux zombies.

## Décisions

- La mort d'un civil à proximité d'une unité fait baisser le moral de cette unité, bien moins que celle d'un camarade.
- Les survivants d'une [poche](../../locations/survivants.md) deviennent des civils dès que sa porte s'ouvre, là où ils sont.
- Les blessés de guerre installés dans une colonie, près de sa mairie, y sont logés sans ordre et consomment comme des colons, sans agir sur leur moral ni leur usure ; ils peuvent être rapatriés en outre-mer ([A-18](../../../OPEN-PROBLEMS.md#a-18--chaîne-sanitaire--blessures-et-usure)).
- Le coût réel d'un sacrifice est la perte de main-d'œuvre.
- La légitimité politique n'est pas simulée.
- Les colons fournissent la main-d'œuvre de la production locale.
- **Travail** (2026-12-26, recommandations adoptées par défaut, révisables) : sans ordre, les colons valides, ni affamés ni assoiffés, travaillent dans l'usine, la raffinerie ou l'hôpital tenu et alimenté près de chez eux, ceux du métier d'abord. Personne ne sort si des zombies sont à côté. La fiche du site et l'étiquette de la commune disent combien travaillent ([A-15](../../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies)).
- **Dans les rues** (2026-12-26, recommandations adoptées par défaut, révisables) : en tile sûre, on les voit aller au travail et en revenir, chercher leurs provisions à la mairie, voir un voisin. Chacun a un nom : le curseur dit qui il est, son métier et où il va ([A-15](../../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies)).
- **Chute d'une colonie** : ses civils deviennent des zombies (perte totale).
- Une colonie peut être installée n'importe où sur le territoire reconquis, dans l'habitat encore debout, là où il n'y a pas de zombie, ni juste à côté.
- **Privation** (2026-12-25, recommandations adoptées par défaut, révisables) : la faim et la soif ne tuent pas seules ; elles rendent malade et empêchent de guérir ([A-15](../../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies)).
- **Incendie** (2026-12-25) : un logement en feu est évacué vers les logements libres les plus proches ; faute de place, on se serre chez les voisins, et ceux qui n'y tiennent pas meurent avec lui.
- **Hygiène** (2026-12-26, recommandations adoptées par défaut, révisables) : les eaux usées là où l'eau courante n'arrive pas, l'eau non potable bue faute d'autre et les logements trop pleins rendent malade ; ceux qui sont de trop se répartissent seuls dès que des logements se libèrent ([A-17](../../../OPEN-PROBLEMS.md#a-17--maladies)).
- **Mobilisation** (2026-12-25, recommandations adoptées par défaut, révisables) : les colons valides les plus proches du point choisi sortent de chez eux et s'y rassemblent en une formation entière, ou pas du tout ; un malade reste chez lui. Chacun garde sa faim, sa fatigue et son expérience ([A-15](../../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies)).
- **Population** : pas d'âge modélisé ; ni vieillissement ni naissances.
- **Représentation** : chaque colon a son dossier, rangé dans celui du bâtiment où il se trouve ; il ne devient une entité que dehors, sous la caméra ou dans la rue d'une tile active ([A-15](../../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies)).
- **Assaut** : les occupants d'un bâtiment ne sont jamais individualisés ; le combat s'y auto-résout, munitions consommées dans le dépôt de la [mairie](../../locations/mairies.md) de la commune ; sans munitions, ils ne se battent plus ([B-02](../../../OPEN-PROBLEMS.md#b-02--génération-des-bâtiments)).
- L'usure psychologique et l'expérience s'appliquent aux colons comme aux soldats ; leur expérience se gagne par le travail et les suit s'ils deviennent ouvriers ou miliciens ([A-18](../../../OPEN-PROBLEMS.md#a-18--chaîne-sanitaire--blessures-et-usure)).
