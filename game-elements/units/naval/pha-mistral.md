# PHA classe Mistral

## Identité

- Catégorie : naval — Contrôle : [A]
- Rôle : porte-hélicoptères amphibie ; navire de commandement, cœur du débarquement.
- Navires : Mistral, Tonnerre, Dixmude.

## Postes

L'équipage n'est pas commandable à bord. Les troupes embarquées redeviennent commandables une fois débarquées.

- Équipage du navire.
- Troupes embarquées : plusieurs centaines de soldats avec leurs véhicules.

## Ordres possibles

- Trajet par waypoints.
- Patrouille stationnaire (zone de mouillage, hippodrome).
- Débarquer : dans un port tenu, mettre à terre ceux qu'il porte ; ailleurs, mettre ses engins à l'eau. **Navette** : les mettre à l'eau et débarquer ses unités, puis ses stocks, sur une grève ([engins de débarquement](engins-de-debarquement.md)). **Rembarquement** : ses engins vont prendre à une grève des unités à terre, et des hélicoptères choisis celles à pied, où qu'elles soient. **Reprendre des stocks** : ses engins rapportent à ses cales un dépôt laissé sur une grève.
- **Héliportage** : des hélicoptères de transport choisis, ordre **Navette**, puis un point à terre ; ils y déposent ses formations à pied, par rotations.
- Fret : charger dans un port tenu, décharger dans un autre, une fois ou en navette.

## Armement

- Défense rapprochée : missiles Mistral, canons de 20 mm, mitrailleuses de 12,7×99 mm.

## Équipement

- Pont d'envol pour hélicoptères : six spots (à vérifier).
- Radier (bassin) pour engins de débarquement.
- Hôpital embarqué, plusieurs dizaines de lits (à vérifier).
- Centre de commandement.

## Besoins logistiques

- Carburant : F-76 (navire), F-44 (hélicoptères embarqués ; en beta 1, le F-34 des hélicoptères de l'armée de Terre) — consommation : élevée.
- Munitions : Mistral, 20 mm, 12,7×99 mm ; celles des hélicoptères, dans sa soute d'aviation.
- Vivres et eau potable pour l'équipage et les troupes (non décomptés en beta 1).
- Santé : matériel médical, médicaments, sang (hôpital).

## Mobilité

- Navire de haute mer.

## Interactions

- Reçoit et ravitaille sur son pont les hélicoptères (Tigre, NH90, Caracal, Guépard, Gazelle) ; embarque : [engins de débarquement](engins-de-debarquement.md), véhicules, infanterie.
- Escorté par des frégates ([FREMM](fremm.md), [FDI](fdi.md)).

## Face aux zombies

- Base sûre au large ; aucune exposition directe.

## Décisions

- Le joueur voit et gère en détail la cargaison embarquée.
- (2026-12-25, recommandation adoptée par défaut, révisable) Il a des **cales** : il porte aussi du fret d'un port à un autre, bien moins qu'un roulier ([D-03](../../../OPEN-PROBLEMS.md#d-03--logistique-automatisée)).
- (2026-12-25, recommandations adoptées par défaut, révisables) Il fait son plein de F-76 et recomplète sa soute d'aviation sans ordre, dans un port tenu ou à portée d'un [BRF](brf.md) ; ses engins de débarquement prennent le leur dans ses réservoirs ([G-01](../../../OPEN-PROBLEMS.md#g-01--frontières-avec-les-zones-non-simulées)).
- (2026-12-25, recommandations adoptées par défaut, révisables) **Hôpital de bord** : les blessés graves montés à bord, dans un port ou par hélicoptère, y sont opérés sans ordre, avec les médicaments, le matériel médical, le sang et l'eau potable qu'il porte ([A-18](../../../OPEN-PROBLEMS.md#a-18--chaîne-sanitaire--blessures-et-usure)). Dans un port tenu, unités et véhicules montent à bord et en descendent sans engin de débarquement ([D-03](../../../OPEN-PROBLEMS.md#d-03--logistique-automatisée)).
- (2026-12-08, opération Roscanvel) Premier navire simulé avec le Charles de Gaulle : il porte des **EDA-R** et les met à l'eau au large d'une plage ([engins de débarquement](engins-de-debarquement.md)).
- (2026-12-15) Les trois PHA sont en mer d'Iroise au départ, entre Brest et Ouessant, la première vague à bord ; au radier, deux EDA-R ou quatre EDA-S. Son panneau nomme les formations qu'il porte, et des engins en navette le vident ([G-06](../../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)).
- (2026-12-15, demande de l'utilisateur ; détail : recommandations adoptées par défaut, révisables) **Pont d'envol** : un clic droit sur le navire avec des hélicoptères choisis les y envoie. Chacun réserve un **spot libre**, s'y pose même si le navire est **en marche**, et le suit ; pont plein, il attend à côté, en vol. Posé, il refait seul son **plein** et ses **munitions** dans la **soute d'aviation** du navire, séparée des stocks que les navettes débarquent ; **débarquer** fait passer ses passagers à bord du navire. En patrouille, un hélicoptère à sa réserve de carburant, ou à court de munitions, rentre au plus proche, dépôt ou pont. Depuis le 2026-12-26, ses troupes embarquent dans les hélicoptères posés sur son pont, par l'héliportage.
- (2026-12-26, recommandations adoptées par défaut, révisables) **Héliportage** : ses formations à pied débarquent par les airs, celles qui ont un véhicule par la mer ; ses blessés graves restent à l'hôpital du bord ([D-03](../../../OPEN-PROBLEMS.md#d-03--logistique-automatisée)). Au départ, chaque PHA a des hélicoptères sur son pont : ceux de transport surtout sur le Tonnerre, qui porte un régiment à pied, les Tigre sur le Mistral, des Gazelle sur le Dixmude ([G-06](../../../OPEN-PROBLEMS.md#g-06--état-initial-du-monde)).
- (2026-12-26, recommandations adoptées par défaut, révisables) Ses **canons de 20 mm** et ses **mitrailleuses** tirent sans ordre sur les zombies de la grève, chacun dans son secteur ([D-02](../../../OPEN-PROBLEMS.md#d-02--ia-des-unités-amies)). Ses missiles Mistral ne sont pas simulés.
