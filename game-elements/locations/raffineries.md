# Raffineries et dépôts pétroliers

## Identité

- Type : raffineries de pétrole brut et grands dépôts d'hydrocarbures.
- **Raffineries** : liste **écrite à la main** (identifiants BD TOPO). Les sept en activité en 2026 (Connaissance des énergies, mise à jour du 29 octobre 2026, d'après l'UFIP et le CPDP) :

| Raffinerie | Commune (département) | Exploitant en 2026 |
|---|---|---|
| Normandie | Gonfreville-l'Orcher (Seine-Maritime) | TotalEnergies |
| Port-Jérôme | Port-Jérôme-sur-Seine (Seine-Maritime) | North Atlantic (ex-Esso) |
| Donges | Donges (Loire-Atlantique) | TotalEnergies |
| Lavéra | Martigues (Bouches-du-Rhône) | Petroineos |
| Fos-sur-Mer | Fos-sur-Mer (Bouches-du-Rhône) | Rhône Energies (ex-Esso) |
| Feyzin | Feyzin (Rhône) | TotalEnergies |
| Antilles | Le Lamentin (Martinique) | SARA |

- Fermées ou converties, **hors du jeu** : Flandres, Reichstett, Berre, Petit-Couronne (arrêtées de 2010 à 2013) ; La Mède et Grandpuits (bioraffineries, plus de pétrole brut).
- **Dépôts pétroliers** : tirés des données (BD TOPO), sans liste écrite à la main.

## Rôle en jeu

- **Raffinage** : une raffinerie remise en service transforme le **Pétrole brut** en carburants : **F-34**, **F-44**, **F-76**, **Gazole routier**, **Essence**, **Jet A-1** ([RESOURCES.md](../resources/RESOURCES.md#carburants)), et en un peu de **Lubrifiants et liquides techniques**, que demandent les engins neufs et la maintenance (2026-12-26, recommandation adoptée par défaut, révisable). Le pétrole brut est importé ([G-03](../../OPEN-PROBLEMS.md#g-03--importations)) : sans raffinerie tenue, les carburants sont des stocks finis.
- Une raffinerie consomme de l'**Électricité** et de la main-d'œuvre : les sapeurs et les ouvriers de sa garnison. Tenue et alimentée, elle raffine **d'elle-même**, lot après lot, le brut livré à ses dépôts, et donne tous les carburants à la fois (2026-12-25, recommandations adoptées par défaut, révisables). Les **colons** des environs y travaillent d'eux-mêmes, des **chimistes** d'abord, et la font aller bien plus vite (2026-12-26, recommandations adoptées par défaut, révisables, [A-15](../../OPEN-PROBLEMS.md#a-15--civils-en-métropole--colonies)).
- Les raffineries sont toutes **portuaires ou au bord d'un fleuve** : le brut arrive par navire. Un grand pétrolier ne remonte ni la Seine ni la Loire ([G-01](../../OPEN-PROBLEMS.md#g-01--frontières-avec-les-zones-non-simulées)) : son brut débarque au Havre ou à Saint-Nazaire, puis finit par le rail ou la route.
- **Dépôts pétroliers** : ils gardent une **partie de leurs stocks** de carburant, à reprendre, comme les bases militaires ([G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)) ; ce sont eux qui font tenir les premières semaines. Aucun n'a de brut : il vient des ports d'outre-mer.
- Dans une région éteinte, elle peut tourner sur **groupes électrogènes**, alimentés en **Gazole routier**, comme le [CTM de Rosnay](ctm-rosnay.md).
- Une **raffinerie** a gardé dans ses cuves des carburants finis, en plus grande quantité qu'un dépôt, et des lubrifiants, mais plus de brut (2026-12-26, recommandation adoptée par défaut, révisable).

## Prise de contrôle

- Y installer une **garnison du génie** de 10, civil ou militaire (règle commune, voir [LOCATIONS.md](LOCATIONS.md#règles-communes)).

## Remise en service

- Une raffinerie est intacte mais à l'arrêt ([G-06](../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)) : elle redémarre une fois tenue, alimentée en électricité et pourvue de brut.

## Données

- Emprises : BD TOPO, d'après la liste écrite à la main ; OpenStreetMap en complément.
- Dépôts : BD TOPO (nature des réservoirs et zones d'activité ; classes exactes à vérifier).

## Décisions

- Sept raffineries, liste écrite à la main ; dépôts tirés des données.
- Une raffinerie transforme le pétrole brut importé en carburants ; elle a besoin d'électricité et d'ouvriers.
- Garnison du génie : 10.
- Les dépôts pétroliers gardent un stock partiel (2026-11-27, recommandation adoptée par défaut, révisable).
- Une raffinerie peut tourner sur groupes électrogènes dans une région éteinte (2026-11-27, recommandation adoptée par défaut, révisable).
- Oléoducs (réseau TRAPIL, oléoduc de défense commune) : **absents de la beta 1**, à reprendre plus tard (2026-11-27, recommandation adoptée par défaut, révisable).
- Sans garnison, les stocks d'un dépôt pétrolier ou d'une raffinerie sont fermés (2026-12-25, recommandation adoptée par défaut, révisable).
- La raffinerie des **Antilles** a son propre terminal : du brut importé y arrive, comme dans un port ([G-03](../../OPEN-PROBLEMS.md#g-03--importations)), et elle tourne dès le début de la partie officielle (2026-12-28, recommandation adoptée par défaut, révisable).

## Questions ouvertes

- Aucune pour l'instant.
