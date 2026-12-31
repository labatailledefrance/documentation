# CAESAR

## Identité

- Catégorie : véhicule lourd — Contrôle : [O] (déplacement, mise en batterie, tir sur une zone désignée par le joueur).
- Rôle : artillerie automotrice de 155 mm.

## Versions

- CAESAR Mk I (camion 6×6).
- CAESAR Mk II (6×6, cabine blindée).

## Postes

Chaque occupant est un soldat individuel, commandable une fois descendu (à bord, ni vu ni commandable : [SYSTEMES](../../systemes/SYSTEMES.md#véhicules)).

- Conducteur.
- Chef de pièce.
- Servants (environ 3).

## Armement

- Canon de 155 mm.
- Arme de bord pour l'autodéfense.

## Équipement

- Conduite de tir automatisée, navigation inertielle.
- Radio.

## Besoins logistiques

- Carburant : F-34 — consommation : moyenne.
- Munitions : Obus de 155 mm explosif, Obus de 155 mm fumigène, Obus de 155 mm éclairant, Obus de 155 mm BONUS, Obus de 155 mm guidé ; Charges propulsives.
- Maintenance : pièces détachées, pneus, Tubes de canon (pas d'usure en beta 1).
- Vivres de l'équipage.

## Mobilité

- Camion à roues, mise en batterie rapide.
- Transportable par : A400M.
- Classe d'itinéraire : camion ([classes d'itinéraire](../UNITS.md#classes-ditinéraire)).

## Interactions

- Tire sur une **zone désignée par le joueur** ; un [JTAC](../infanterie/operateur-radio-jtac.md) à portée du point visé lui donne la précision de sa munition ; sans lui, l'écart est plus grand.
- Ravitaillé par : [camions logistiques](../vehicules-legers/camions-logistiques.md).

## Face aux zombies

- Les obus explosifs sont efficaces sur une horde regroupée.
- Les obus éclairants rendent, la nuit, la vue de jour autour du point visé ; leur lumière attire les zombies qui l'aperçoivent.
- Les obus antichars (BONUS) et guidés sont un gaspillage.
- Consommation de munitions énorme : chaque frappe se paye en logistique.

## Décisions

- (2026-12-19, [G-05](../../../OPEN-PROBLEMS.md#g-05--effets-des-armes-nucléaires)) Ses obus explosifs sont des explosions décrites par leur **rendement** : souffle selon la surpression, éclats dans un rayon au catalogue (humains, et tête des zombies depuis le 2026-12-20), cratère au sol ; la distance de sécurité de tir est tirée du rendement ([Explosions](../../systemes/SYSTEMES.md#explosions)).
- Le bruit des tirs attire les zombies vers la batterie. Voir [ZOMBIES.md](../../zombies/ZOMBIES.md).
- Beta 1 (2026-12-01) : arme d'autodéfense simulée, une mitrailleuse de 7,62 (à vérifier) ; le canon de 155 mm est entré en jeu avec les tirs indirects (2026-12-08, ci-dessous) : il tire en mission de feu.
- (2026-12-08, opération Roscanvel, [F-03](../../../OPEN-PROBLEMS.md#f-03--modding)) Les CAESAR du scénario `roscanvel` (supprimé le 2026-12-28) tiraient **depuis Ouessant** sur la **seule partie** de la presqu'île de Roscanvel **à portée** : la portée réelle du 155 mm reste au catalogue ([E-02](../../../OPEN-PROBLEMS.md#e-02--format-des-données)), sans être allongée pour couvrir toute la presqu'île.
- (2026-12-25, [A-11](../../../OPEN-PROBLEMS.md#a-11--météo-et-marées)) Une mission de feu choisit ses obus : **explosifs** ou **éclairants**. Il emporte surtout des explosifs, et quelques éclairants.
- **Mk II** (2026-12-26, recommandations adoptées par défaut, révisables) : la seconde version est en jeu. Même canon, mêmes obus ; un porteur plus puissant et une cabine blindée, un peu plus lourd. Un régiment d'artillerie a une batterie de chaque version. Elle se construit à la même usine.
