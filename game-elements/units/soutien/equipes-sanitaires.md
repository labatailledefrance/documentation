# Équipes sanitaires

## Identité

- Catégorie : soutien — Contrôle : [O]
- Rôle : décontamination des zones (évacuation et traitement des corps de zombies et d'humains).
- Statut : équipes dédiées, formées et équipées pour manipuler les corps, de deux origines : **équipes civiles** et **brigade d'évacuation des corps** de l'armée, qui y ajoute ses moyens du génie (terrassement, incinérateurs) ([G-06](../../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)).

## Ordres possibles

- **Incinérer** (2026-12-12) : clic droit sur un incinérateur ; l'équipe y est affectée et va d'elle-même chercher les corps, le plus proche d'abord, pour les y brûler. Avec un camion affecté au même incinérateur, elle le charge d'un maximum de corps avant de le ramener ([A-16](../../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)).
- **Enterrer** (2026-12-24) : clic droit sur une fosse commune ; de même, jusqu'à ce qu'elle soit pleine ([A-16](../../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)).
- **Décontaminer** : voir les décisions.

## Armement

- Aucun.

## Équipement

- Équipements de protection (combinaisons, gants, masques).
- Sacs mortuaires, brancards, véhicules utilitaires ou camions pour le transport des corps.

## Besoins logistiques

- Sacs mortuaires : un par corps ramassé.
- Bois (incinération).
- Carburant : gazole routier — consommation : faible.
- Vivres : rations de combat, eau potable.

## Interactions

- Travaillent avec les sites de traitement des corps : fosses communes et incinération ([CONSTRUCTIONS.md](../../constructions/CONSTRUCTIONS.md#logistique-et-soutien)).
- Une fosse commune est creusée par des engins du génie, ou par la brigade d'évacuation des corps elle-même, avec ses engins de terrassement ([EGAME](../vehicules-lourds/genie/egame.md), [EBG](../vehicules-lourds/genie/ebg.md)), ou à la pelle, par des sapeurs ou des équipiers sanitaires (2026-12-24).

## Face aux zombies

- Aucun rôle de combat ; elles travaillent dans des zones déjà nettoyées et doivent être protégées.

## Décisions

- La brigade d'évacuation des corps n'a **pas d'armement** et creuse elle-même ses fosses communes (2026-11-29).
- **Deux formations** ramassent les corps, avec les mêmes règles : les équipes civiles et la brigade d'évacuation des corps (2026-11-29, [A-16](../../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)).
- **Ordre de décontamination** : le joueur pose un waypoint sur la zone à décontaminer ; l'équipe s'en charge seule (évacuation des corps vers un site de traitement, puis traitement) ([A-16](../../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)).
- **Tout le monde peut décontaminer**, mais seules les équipes sanitaires, civiles ou de la brigade d'évacuation des corps, le font **sans risque pour leur santé physique**. Les autres risquent de tomber malades ([A-17](../../../OPEN-PROBLEMS.md#a-17--maladies)).
- (2026-12-05, beta 1) Un type d'unité **équipier sanitaire**, sans arme ; ordre **Décontaminer** pour tous les fantassins : les corps de la zone vont au tas de son centre, que les camions chargent ensuite ([A-16](../../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)). Une équipe sanitaire est posée à la FOB Ouessant.
- **Moral** : manipuler les corps baisse le moral de tous, équipes sanitaires comprises, et augmente leur usure psychologique ; personne ne s'y habitue. Les équipes doivent donc être relevées comme les combattants ([A-18](../../../OPEN-PROBLEMS.md#a-18--chaîne-sanitaire--blessures-et-usure)).
- (2026-12-12) **Affectation à un incinérateur** par clic droit : l'équipe ramasse seule les corps, le plus proche d'abord, et les brûle à l'incinérateur ; avec un camion affecté aussi, elle le charge au maximum avant de revenir ([A-16](../../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)).
- (2026-12-27, choix par défaut, révisables) **Sacs mortuaires** : chaque équipier en emporte quelques-uns et refait son plein au dépôt à portée. Mettre un corps en sac pèse moins sur son moral et l'use moins ; sans sac, il ramasse quand même ([A-16](../../../OPEN-PROBLEMS.md#a-16--gestion-des-corps)).

## Questions ouvertes

- (2026-12-12) Les corps qu'une équipe affectée à un incinérateur va chercher : seulement dans la commune de l'incinérateur, ou partout, le plus proche d'abord ? (Beta 1, par défaut : dans sa commune, à sa portée, sauf les corps proches d'un zombie.)
- (2026-12-12) Le camion affecté : le même clic droit, avec l'équipe dans la sélection, ou un clic droit à part, camion seul ? L'équipe monte-t-elle dans le camion entre deux ramassages ? (Beta 1, par défaut : l'un ou l'autre ; l'équipe va à pied.)
