# CTM de Rosnay

## Identité

- Type : centre de transmissions de la Marine (CTM), émetteur à très basse fréquence vers les sous-marins.
- Lieu : Rosnay (Indre).
- Exemplaire unique : pour limiter la complexité, c'est le **seul CTM en état de marche** du jeu.

## Rôle en jeu

- Tant qu'il émet, le joueur peut ordonner des tirs de M51 depuis les [SNLE](../units/naval/snle-triomphant.md), après un **vote des joueurs** ([H-04](../../OPEN-PROBLEMS.md#h-04--vote-sur-les-actions-irréversibles)).
- **Délais** (à partir du vote acquis) : l'ordre met **5 minutes** à être transmis ; une fois la transmission terminée, le missile part et met **20 minutes** à arriver ; ses dix têtes arrivent à quelques secondes d'écart (2026-12-18). Un tir ordonné part même si le site est perdu entre-temps. Le vol dure 20 minutes quelle que soit la cible.
- **Plusieurs tirs** peuvent être ordonnés en parallèle, sur des cibles différentes.
- Sans lui, les SNLE ne peuvent pas tirer ; l'autre arme nucléaire, l'ASMP-A, reste tirée par les Rafale M du [Charles de Gaulle](../units/naval/charles-de-gaulle.md) ([SYSTEMES.md](../systemes/SYSTEMES.md#dissuasion-nucléaire)).

## Prise de contrôle

- Y installer une **garnison du génie** de 10, civil ou militaire (règle commune, voir [LOCATIONS.md](LOCATIONS.md#règles-communes)). Elle sert aussi de personnel pour l'émetteur.

## Remise en service

- **Électricité** : soit la région de Rosnay est alimentée par une [CNPE](cnpe.md) ou un [barrage](barrages.md) remis en service, soit le CTM tourne sur ses groupes électrogènes, avec du **Gazole routier** livré régulièrement. En beta 1 (2026-12-18), l'électricité régionale n'est pas simulée : il émet sur ses groupes, avec du Gazole routier pris aux dépôts de son emprise, une quantité par transmission.
- **Personnel** : la garnison du génie.

## Données

- Emprise du site : BD TOPO (à vérifier : présence et classement du site dans les données).

## Décisions

- Le CTM de Rosnay est le seul CTM en état de marche. Les autres CTM réels ne sont pas utilisables dans le jeu.
- Il permet d'ordonner des tirs de M51.
- Transmission d'un ordre de tir : 5 minutes ; vol du missile : 20 minutes. Un tir ordonné part même si le site est perdu. Durée de vol fixe, quelle que soit la cible.
- Plusieurs tirs en parallèle, sur plusieurs cibles.
- Pour émettre, il lui faut du personnel du génie, civil ou militaire, et de l'électricité : celle de sa région si elle est alimentée, sinon du gazole pour ses groupes électrogènes.

- (2026-12-18, recommandations adoptées par défaut, révisables) **CTM tenu** : la garnison est comptée dans une emprise autour du lieu (rayon au catalogue) ; ses **groupes électrogènes** prennent du **Gazole routier** aux dépôts de l'emprise, une quantité par transmission (au catalogue). L'électricité régionale n'étant pas encore simulée ([G-04](../../OPEN-PROBLEMS.md#g-04--énergie)), il émet toujours sur ses groupes. Le CTM doit être tenu à la demande et au vote acquis ; perdu ensuite, le tir part quand même. Le panneau Dissuasion montre sa garnison et son carburant.

## Questions ouvertes

- Aucune pour l'instant.
