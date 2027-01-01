# Développement

Comment le code de **La Bataille de France** est organisé, vérifié, publié et déployé. La conception du jeu est dans le [README](../README.md) et les [problèmes ouverts](../OPEN-PROBLEMS.md) ; cette page décrit la fabrique.

Pour contribuer, lire d'abord [CONTRIBUTING.md](https://github.com/labatailledefrance/.github/blob/main/CONTRIBUTING.md) : langue, licence et DCO, commits signés, règles du code, assets. Cette page ne le répète pas.

## Dépôts

Tous publics, dans l'organisation [`labatailledefrance`](https://github.com/labatailledefrance).

| Dépôt | Rôle |
|---|---|
| [.github](https://github.com/labatailledefrance/.github) | CONTRIBUTING, SECURITY, modèles d'issues et de PR ; **workflows réutilisables** appelés par les autres dépôts |
| [beta1-common](https://github.com/labatailledefrance/beta1-common) | Bibliothèque partagée : positions (`geo`), `Reader` et `Writer` binaires (`codec`), messages et handshake (`protocol`), aléatoire déterministe (`rng`), formats des tiles, du graphe routier, de la carte et des lieux, catalogue et affichage envoyés au handshake, emprise des constructions. Sa crate `beta1-mods` lit les mods (`mod.toml`, ordre de chargement, `assets.toml`) pour le serveur et l'outil d'assets |
| [beta1-server](https://github.com/labatailledefrance/beta1-server) | Serveur de simulation : Bevy sans rendu, 20 Hz, WebSocket ; il fait autorité |
| [beta1-client](https://github.com/labatailledefrance/beta1-client) | Client natif (Linux, Windows) : Bevy, plusieurs threads ; il affiche et envoie des ordres ; contient l'**éditeur de scénario** (entrée du menu principal, `--editeur`) : on pose les objets du catalogue sur le relief, il écrit le TOML du scénario d'un mod, ses plans de construction et ses monuments ; distribué en releases signées et attestées |
| [beta1-editor](https://github.com/labatailledefrance/beta1-editor) | **Archivé** : l'ancien éditeur de scénario, dépôt à part qui embarquait le client ; l'éditeur est maintenant dans le client |
| [beta1-datachain](https://github.com/labatailledefrance/beta1-datachain) | Chaîne de données, portée de P-07 et P-26 : IGN et INSEE vers tiles de 1 km, graphe routier, carte et lieux ; prévisions de Météo-France ; image lancée par le chart `game` (Job `datachain`, CronJob `meteo`) |
| [beta1-assets](https://github.com/labatailledefrance/beta1-assets) | Manifeste des assets tiers (lockfile : URL, taille, SHA-256, licence) et outil `assets` (téléchargement, vérification, conversion : Blender pour les maillages, Rust pour les textures et les sons), portés de P-24 à P-26 ; image lancée en Job `assets` par le chart `game` ; aucun asset dans git. L'outil convertit aussi les assets des mods, déclarés dans leur `assets.toml` |
| [beta1-helm](https://github.com/labatailledefrance/beta1-helm) | Chart `game` : un monde sur Kubernetes (serveur, tiles et assets avec leurs Jobs de production, serveur de données, ingress, NetworkPolicies) |
| [documentation](https://github.com/labatailledefrance/documentation) | Conception du jeu (ce dépôt) |
| [prototypes](https://github.com/labatailledefrance/prototypes) | Prototypes techniques jetables (P-00 à P-28 ; P-24 à P-28 restent en local, non versionnés), dont on porte le code |
| [analyse](https://github.com/labatailledefrance/analyse) | Outils d'analyse du code : graphe d'appels et graphe ECS des dépôts Rust (index SCIP de rust-analyzer), archéologie git, règles d'architecture vérifiées en CI, revue d'une branche avant sa PR, rapport de structure ; dans une base DuckDB qu'on interroge en ligne de commande ou en SQL |
| [agent](https://github.com/labatailledefrance/agent) | Configuration de Claude Code (instructions, skills, agents) |

Dépendances entre dépôts :

```
                 beta1-common (tag vX.Y.Z)
               /        |          \
   beta1-server   beta1-client   beta1-datachain ──> tiles
         |              |                              |
   image ghcr.io   release GitHub     beta1-assets ──> assets
         |       (archives signées)                    |
         └──> beta1-helm (chart game, image donnees) <─┘
```

`server`, `client` et `datachain` épinglent `beta1-common` sur **le même tag** (`version = "=0.2.0", git = …, tag = "v0.2.0"`). Le protocole porte un **fingerprint** (hash BLAKE3 de ses sources, calculé par `build.rs`) que client et serveur comparent au handshake : un client d'une autre version est refusé. Monter `beta1-common`, c'est donc livrer client et serveur ensemble : un protocole changé demande une release du client le même jour, sans toucher à la partie ([H-01](../OPEN-PROBLEMS.md#h-01--architecture--serveur-unique-faisant-autorité)).

## Standard

Les règles sont dans CONTRIBUTING ; voici ce qui les fait respecter.

| Règle | Vérifiée par |
|---|---|
| Format (`max_width = 120`) | `cargo fmt --check` |
| Aucun avertissement | `cargo clippy --all-targets -- -D warnings`, `RUSTFLAGS=-D warnings` |
| Pas d'`unsafe` | `unsafe_code = "forbid"` dans `Cargo.toml`, dont la CI contrôle la présence |
| Dépendances : licence compatible AGPL, pas de vulnérabilité connue, sources autorisées | `cargo deny check` |
| Dépendances à leur dernière version (sans délai d'attente depuis le 2026-12-02) | revue de la PR ; Dependabot chaque semaine, sans `cooldown` |
| Actions GitHub épinglées par SHA | zizmor |
| Déterminisme (même hash d'état à 1 et 16 threads) | `--determinism` du serveur, puis son banc de référence (un combat dans Brest), en CI |
| Même jeu d'une version à l'autre (mêmes ordres, même hash d'état) | `--rejeu` du serveur sur une partie enregistrée, à la main |
| Le décodeur ne panique sur aucune entrée | fuzzing (`cargo fuzz`) de `beta1-common` |
| Le client démarre et répond à toutes ses touches, ses pipelines sont acceptés | l'application entière dans un essai de `beta1-client` (menu, options, partie, partie et chantiers dans les vraies tiles de Brest, éditeur), sans fenêtre, sur le périphérique de wgpu qui vérifie tout et ne dessine rien (`NOOP`) |
| Pas de secret dans l'historique | gitleaks |
| Ordre des systèmes explicite (aucune ambiguïté) | détection d'ambiguïté de Bevy en erreur, au démarrage du serveur en CI |
| Catalogue valide (champs connus, références, bornes), partie entière montée sans être jouée (aucun système sans ordre) | `beta1-server --check` |
| JSON Schema du catalogue à jour | régénéré en CI et comparé à la version du dépôt |
| Architecture : fonctions et fichiers bornés, un domaine n'écrit que ses données, pas de cycle entre domaines, pas de doublon, cadence du tick jamais en dur | `analyse regles` (job `analyse`), contre l'`analyse.toml` du dépôt, hors de la dette d'`analyse-dette.toml`, qui ne peut que rétrécir |
| Revue de l'implémentation avant chaque PR | `analyse revue <dépôt>`, résumée dans la section « Revue d'analyse » de la PR (un hook de Claude Code refuse la PR sans elle) |

L'analogie : chaque dépôt est un service, `.github` est sa **bibliothèque de pipelines** partagée, versionnée comme une dépendance. Un dépôt appelle `labatailledefrance/.github/.github/workflows/rust.yml@<SHA> # v2.0.0` : changer de version de pipeline est une PR explicite, jamais une dérive silencieuse.

Chaque CI se termine par le job `discord` (workflow `discord.yml`, qui attend tous les autres) : le résultat, avec le dépôt, la branche ou le tag, le déclencheur, le commit, l'heure de début et les jobs en échec, arrive dans le salon `#github-actions` du [Discord](https://discord.gg/Zv2uUnNeEB), par un webhook rangé dans le secret d'organisation `DISCORD_WEBHOOK`. Sans ce secret (PR d'un fork, Dependabot), rien n'est envoyé ; un nouveau job s'ajoute à ses `needs`.

## Organisation du serveur

Décisions : [E-02](../OPEN-PROBLEMS.md#e-02--format-des-données), [F-01](../OPEN-PROBLEMS.md#f-01--moteur), [F-03](../OPEN-PROBLEMS.md#f-03--modding).

### Données et code

Ce qui **décrit** le jeu est en données ; ce qui le **fait tourner** est en Rust. Comme dans Kubernetes : la ressource est déclarative, le controller est compilé.

- **Catalogue** : un fichier TOML par objet (unité et ses versions et postes, véhicule compris (une unité avec une motorisation), arme, munition, ressource, recette, construction, plan de construction, régiment, modèle de formation (D-01), lieu, paramètres des zombies, scénario et état initial), référencé par identifiant. Les textes affichés sont des clés de traduction (Fluent, français seul au début, E-05).
- **Validation stricte au démarrage** : champs inconnus refusés, références et bornes vérifiées ; le serveur ne démarre pas sur une erreur. `beta1-server --check` en CI ; JSON Schema versionné dans le dépôt, vérifié à jour en CI, pour l'éditeur de texte.
- **Compilation au chargement** en une ressource `Catalogue` indexée par entiers ; son hash entre dans le hash d'état. Le client le reçoit au handshake (types dans `beta1-common`).
- **Pas de rechargement à chaud** : une donnée changée, c'est un redémarrage, donc un monde remis à zéro (jamais sur la partie officielle sans l'accord de l'utilisateur, 2026-12-31, [A-13](../OPEN-PROBLEMS.md#a-13--sauvegardes)). Les assets, les styles régionaux et les nombres des marquages routiers et des ponts générés sont hors du hash d'état (hash d'affichage) : changer un pack de textures demande un redémarrage, sans remise à zéro.
- **Tout est mod**, à la manière de Factorio : le contenu de base est le mod `base` (`beta1-server/mods/base/`, dans l'image), chargé comme les autres. Chaque mod a un `mod.toml` (identifiant, version, dépendances) ; l'ordre suit les dépendances, puis l'ordre déclaré. Les mods d'un opérateur arrivent par une PVC, listés dans les values du chart `game` ; la partie officielle ne charge que `base`. Pas de code de mod chargé à l'exécution ; un mod de comportement est un fork. Un mod est un dossier autonome, assets compris (`assets.toml` : fichier du dossier ou source externe, licence obligatoire, identifiants préfixés par le mod, surcharge par `remplace`, 10 Mo au plus par asset) ; la liste des licences permises ne s'impose qu'à `base`. Il déclare aussi des monuments (objet `monument` : un modèle à la place des bâtiments générés, de l'affichage, hors du hash d'état), et des surcharges de tiles : les siennes dans un fichier de surcharges (objet `surcharge_batiments`), les bâtiments de scénario et les dégâts initiaux dans un scénario (`[[scenario.batiments.supprimes]]`, `ajoutes`, `endommages`). Elles sont dans le catalogue ; `beta1-common` (module `surcharges`) les applique à une tile, de la même façon au serveur et au client.
- **Instantanés** : ils portent leur format, le numéro et la structure de chaque objet du catalogue, les tiles, le scénario et la saison. Un format plus ancien se migre ; un objet retiré ou changé de structure, d'autres tiles ou un autre scénario empêchent la reprise (A-13, H-07).

### Plugins et phases

```
beta1-server/src/
  main.rs          CLI, assemblage des plugins
  app.rs           les phases et leur ordre : le seul endroit où lire le flux d'un tick
  catalogue/       chargement des mods, fusion et validation
  tiles/           actives, inertes, sûres ; terrain
  zombies/         perception, relais, champs, déplacement
  commandement.rs  organigramme des formations, décomposition des ordres par le chef (D-01)
  unites/          ordres, IA (D-02), déplacement, embarquement
  aeronefs.rs      vol, poser, carburant, soute
  combat/
  logistique.rs    dépôts, demandes et livraisons
  routes/          CCH, tâches de fond à tick fixé
  reseau/          WebSocket, handshake, send queue, quota des ordres coûteux
  etat/            registre de l'état : ce que chaque domaine inscrit est sauvé, repris et haché
  sauvegarde/      fichiers des instantanés, reprise, archives
  determinisme.rs  hash d'état
mods/base/         le contenu de base : mod.toml, TOML, textes Fluent, assets.toml
```

- Un **plugin par domaine** : il possède ses composants, ses systèmes et ses messages ; il lit les composants des autres, n'écrit que les siens (règle `ecriture-hors-domaine` d'`analyse`, en CI).
- Les plugins ne s'appellent pas : ils échangent des **messages** (`combat` émet `ZombieAbattu`, `logistique` le consomme).
- Un domaine **inscrit son état** dans son plugin, une ligne par donnée ([A-13](../OPEN-PROBLEMS.md#a-13--sauvegardes)) : une ressource (`inscrire_ressource`), des entités numérotées (`inscrire_entites`), un de leurs composants (`inscrire_composant`), un message lu au tick suivant (`inscrire_messages`). L'essai `tests/essais/etat.rs` échoue sur ce qui n'est ni inscrit, ni déclaré hors de l'état.
- Un tick suit des **phases** dans un ordre fixe : Entrees, Tiles, Perception, Decision, Mouvement, Combat, Logistique, Nettoyage, Sortie.

```rust
#[derive(SystemSet, Debug, Clone, PartialEq, Eq, Hash)]
pub enum Phase { Entrees, Tiles, Perception, Decision, Mouvement, Combat, Logistique, Nettoyage, Sortie }

app.configure_sets(FixedUpdate, (Phase::Entrees, Phase::Tiles, /* … */ Phase::Sortie).chain());
```

- **Détection d'ambiguïté** en erreur : deux systèmes qui touchent la même donnée sans ordre déclaré empêchent le démarrage.
- Chaque plugin se teste seul, dans une `App` minimale avec un petit catalogue de test. Les essais d'intégration tiennent en un binaire (`tests/essais/`, un fichier par sujet).

## Pipelines

### Sur chaque PR

| Workflow | Contrôles |
|---|---|
| `rust` | format, clippy, tests (`nextest`), `cargo deny`, test de déterminisme ; clippy aussi sous Windows pour le client (entrée `plateformes`) ; essais répartis sur quatre machines pour le serveur (entrée `repartis`), le contrôle exigé est alors leur bilan ; données d'essai publiées par la chaîne, vérifiées par leur SHA-256 (entrées `donnees` et `donnees-sha256`) : un essai qui en a besoin échoue si elles manquent, et le test de déterminisme les a aussi |
| `securite` | zizmor (workflows), gitleaks (secrets, tout l'historique), Semgrep CE (SAST), hadolint et trivy (Dockerfiles, configuration) |
| `codeql` | CodeQL (Rust, Actions) |
| `analyse` | règles d'architecture du dépôt (`analyse regles` : index rust-analyzer, `analyse.toml`, dette) ; rapport dans le résumé du job |
| `dco` | `Signed-off-by` de l'auteur sur chaque commit |
| `chart` | `helm lint`, kubeconform, kube-linter (`beta1-helm`) |
| fuzzing | 60 s sur une PR, 30 min chaque nuit (`beta1-common`) |

Chaque dépôt appelle ceux qui le concernent, et son ruleset sur `main` les **exige** : une PR qui en échoue un ne peut pas être fusionnée.

| Dépôts | Checks requis |
|---|---|
| `beta1-common`, `beta1-server`, `beta1-client` | `rust`, `securite`, `codeql` (Rust, Actions), `dco`, `analyse` ; fuzzing pour `beta1-common` ; lints sous Windows pour `beta1-client` |
| `beta1-helm` | `chart`, `securite`, `codeql` (Actions), `dco` |
| `.github`, `beta1-datachain`, `beta1-assets`, `documentation`, `prototypes`, `agent` | `securite`, `codeql` (Actions), `dco` |

### À la demande

- **Couverture** (`couverture`, `beta1-server`) : les essais et 2 000 ticks du scénario officiel, compilés avec les compteurs de LLVM ; `analyse couverture` ramène les passages aux fonctions du graphe d'appels et dit quels modules sont peu éprouvés et quelles fonctions rien ne fait tourner. Rapport dans le résumé du job, relevé LCOV en artefact. Trop lent pour chaque PR, il n'en bloque aucune.
- **Essai à l'écran** (`ecran`, `beta1-client`) : le client joue contre l'image du serveur publiée par `main` et prend une capture par vue, avec un rendu logiciel : à Brest, un exemplaire de chaque unité, hélicoptère et construction ; à Ouessant et en mer d'Iroise, la partie officielle telle qu'elle commence ; de jour, au couchant, de nuit, sous la pluie, la neige, le brouillard et la tempête ; puis la carte, les panneaux et les options. On regarde les captures, en artefacts du job, avant une release ou après un changement qui se voit. Il montre ce qui s'affiche, pas à quelle vitesse.
- **Banc du client** (`banc`, `beta1-client`) : le combat de Brest, enregistré par la CI du serveur, rejoué par le client sur ses vraies tiles à 60 images par seconde, vu de quatre hauteurs. Durée d'une image et systèmes les plus coûteux dans le résumé du job ; `main` se mesure à la suite sur la même machine, et le résumé commence par ce qui change. Sans carte graphique : seul le travail du processeur se mesure ; en jeu, `LBDF_MESURE=1` donne aussi celui de la carte.

### Après fusion ou sur un tag

- **Images** (`image`) : construites sur une base `dhi.io` (Docker Hardened Images), publiées sur `ghcr.io/labatailledefrance/<dépôt>` (sauf `donnees`, le nginx des données, construite par `beta1-helm`) avec SBOM et provenance, scannées par trivy (les vulnérabilités critiques ou élevées corrigeables bloquent), **signées** par cosign sans clé (identité OIDC du workflow) et attestées (SLSA v1). Les PR n'en construisent pas : celles des forks n'ont pas les secrets de dhi.io.
- **Binaire du client** (`binaire`, sur un tag `v*` de `beta1-client`) : une archive par système, Linux x86_64 (`tar.gz`) et Windows x86_64 (`zip`), chacune **signée** par cosign sans clé (bundle Sigstore) et attestée (SLSA), publiées dans la release GitHub ; les joueurs la vérifient avant de la lancer (`cosign verify-blob`, `gh attestation verify`). Pas de signature par le système (certificat Windows) pour l'instant ([F-04](../OPEN-PROBLEMS.md#f-04--plateformes-cibles)). Lancé à la main (`workflow_dispatch`) sur une branche, le même workflow produit des archives d'essai non signées, gardées 7 jours en artefacts. L'éditeur de scénario est dans ces archives (entrée du menu principal, `--editeur`).
- **Jeu d'essai de Brest** (`beta1-datachain`) : les vraies tiles que la CI de la chaîne calcule, celles de Brest et celles où la partie officielle commence en métropole (Ouessant, le mouillage en mer d'Iroise, Roscanvel ; pas l'outre-mer), leur graphe routier, leurs lieux et leurs index, rangés comme une publication que le serveur ouvre telle quelle, en release GitHub nommée d'après leurs empreintes ; les essais du serveur et du client, le banc de référence et l'essai à l'écran tournent dessus.
- **Banc de référence** (`beta1-server`, `examples/banc`) : deux scènes toujours identiques, un combat dans les vraies rues de Brest (forces, ordres, incendie, un zombie par habitant) et un feu de lande sur toute l'île d'Ouessant, chronométrées : durée des ticks (médiane, p99, maximum), avec et sans l'attente des tâches de fond (le banc enchaîne les ticks, sans leur laisser le temps qu'elles ont en jeu), mémoire, et débit reçu par joueur quand vingt regardent la première. Une ligne par version de `main` dans `banc.csv` et `lande.csv`, en release `banc` ; sur une PR, les chiffres sont dans le résumé du job, à côté des derniers de `main`. Les machines de GitHub ne se valent pas : le processeur est noté avec eux, et un petit écart ne prouve rien. Une mesure qui compte se refait sur une seule machine, les deux versions à la suite.
- **Chart** (`chart`) : publié en OCI sur `ghcr.io/labatailledefrance/charts/game` et signé de la même façon ; une version publiée ne change plus, un chart modifié sans changer de version est refusé dès la PR.

La signature tient lieu d'approbation : l'image a été produite par **notre** workflow, depuis **notre** dépôt. Elle est vérifiée au déploiement.

## Protection des dépôts

- Ruleset **« main protégée »** sur chaque dépôt : PR obligatoire, checks requis verts, commits **signés**, historique **linéaire**, ni suppression ni force-push, fils de discussion résolus. Aucune exception, administrateurs compris.
- Fusion en **squash** : GitHub signe le commit fusionné.
- Les workflows d'un **contributeur extérieur** ne tournent qu'après approbation d'un mainteneur : une PR ne peut pas exécuter de code sur la CI sans qu'on l'ait lue.
- Workflows en `permissions: {}` par défaut ; chaque job demande le minimum (`contents: read`, `packages: write` pour publier, `id-token: write` pour signer).

## Déployer

Le monde officiel tourne sur `srv.labatailledefrance.fr` (k3s, ingress Traefik), namespace `labatailledefrance`. Le cluster n'a pas de contrôle d'admission : la vérification se fait **avant** l'installation, à la main.

1. Relever les digests des images publiées par la CI de `beta1-server`, `beta1-datachain`, `beta1-assets` et `beta1-helm` (image `donnees`, le nginx des données).
2. Vérifier les signatures du chart et des quatre images avec **cosign ≥ 3** (la version des distributions ne lit pas les signatures en bundle OCI).
3. Sur srv : `KUBECONFIG=/etc/rancher/k3s/k3s.yaml helm upgrade game oci://ghcr.io/labatailledefrance/charts/game …`, images **par digest**.
4. Si le protocole a changé (fingerprint de `beta1-common`), publier en même temps une **release du client** (tag `v*` de `beta1-client`) : les anciens clients affichent « Nouvelle version du jeu » et ne se connectent plus. L'éditeur de scénario, dans le client, suit avec la même release.

### Instantanés et archives

Le serveur écrit un instantané du monde toutes les 5 minutes sur son volume (`state`, monté sur le dossier `--sauvegardes`), un dernier à l'arrêt demandé (SIGTERM, deux minutes de délai de grâce), et garde les plus récents de ce monde. Une mise à jour du serveur **reprend la partie**, même écrite par une version plus ancienne, et refuse de démarrer si elle ne sait pas le faire ([A-13](../OPEN-PROBLEMS.md#a-13--sauvegardes)) ; `--partie-gardee` la reprend d'avance, sans la jouer. Pour que cela reste vrai :

- **une section de l'état s'écrit autrement** : augmenter `sauvegarde::FORMAT` et écrire l'étape qui y mène (`src/sauvegarde/migrations.rs`), dans la même PR ;
- **un objet de plus dans `base`** : lui donner le numéro suivant dans `mods/base/numeros.toml` ; aucun numéro ne change ni ne se réutilise ;
- **un objet retiré, ou de structure changée** (une arme de plus sur un véhicule, par exemple) : écrire aussi une étape, sinon la partie est refusée ;
- **tiles, scénario, saison** : ils ne changent pas sans l'accord de l'utilisateur.

La CI joue une partie avec l'image de `main`, puis la fait reprendre par la branche. Une partie neuve ne commence qu'en changeant de saison : le **dernier instantané du monde fini** est alors **archivé** dans le dossier `archives/` de ce même dossier, jamais repris ; c'est le corpus du rejeu et du rewrite ([H-07](../OPEN-PROBLEMS.md#h-07--remise-à-zéro-du-monde)). Pour remettre le monde à zéro sans rien changer d'autre, l'administrateur change la **saison** (`--saison`, `server.saison` du chart) ; changer de scénario fait de même. Les archives grossissent à chaque remise à zéro : le **ménage revient à l'opérateur**, rien ne les supprime seul. Il en va de même du dossier `ordres/`, où chaque partie est **enregistrée** : tout ce qui entre dans la simulation, à rejouer avec `--rejeu` ([A-12](../OPEN-PROBLEMS.md#a-12--déterminisme-et-multijoueur)).

### Essais en prod

La beta s'essaie **en prod** (décision du 2026-12-22 : la beta n'a aucun joueur). Il n'y a plus de preprod (supprimée de srv le même jour) ni d'essais sur le poste du développeur : **la CI compile, lint et teste** chaque PR ; le jeu tourne seulement sur srv, redémarré chaque nuit à minuit et mis à jour tant que la partie est gardée, sinon sur décision explicite ([mise à jour de nuit](https://github.com/labatailledefrance/beta1-helm/blob/main/mise-a-jour/README.md)), et s'essaie à l'écran avec la release du client ou par le pilote du serveur.

### Tiles et assets

Tout le jeu tient dans un namespace ([H-06](../OPEN-PROBLEMS.md#h-06--diffusion-des-tiles)) :

```
Job datachain-<hash> : PVC sources (~720 Go) ──écrit──> PVC tiles (~100 Go)
Job assets-<hash>    : PVC assets, sources/  ──écrit──> publications/
  (avec le CronJob meteo, seuls pods qui sortent, en 443)  │ lecture seule
                     ┌────────────────────────────┴───────────────┐
               server (jeu) : tiles                données (nginx) : tiles, assets
                          attendent <id>/COMPLET, cache immutable
Traefik : /tiles/, /assets/, /publications.json → données ; /ws, /etat, /catalogue → server ; le reste → le site
```

Chaque publication est adressée par ses **entrées** (digest de l'image `beta1-datachain` et zones pour les tiles, digest de l'image `beta1-assets` pour les assets ; le digest fixe le manifeste des sources et le code) : le chart sait quel dossier servir avant qu'il existe, et `/publications.json` en donne les deux chemins au client. Chaque Job tourne à chaque `helm install` ou `upgrade` ; il sort aussitôt si le dossier existe, sinon il le produit à part (`<id>.partiel`) puis le renomme. La première génération des tiles dure des heures : `helm` rend la main, le jeu attend. Les PVC survivent à `helm uninstall`. Pour remplir les PVC à la main avant les Jobs (sources déjà présentes, modèles qu'on ne peut télécharger depuis srv) : `stockage.noeud` et Jobs suspendus, voir « Première installation » du README de `beta1-helm`.

Les NetworkPolicies (tout fermé, sauf l'entrée depuis Traefik et la sortie en 443 des Jobs et de la météo) ne filtrent un pod neuf qu'après quelques secondes (course de kube-router, piste ouverte dans H-06).

Les mods d'un opérateur (`mods.liste` des values) sont des dossiers de la PVC `mods`, montés à côté de `base` ([F-03](../OPEN-PROBLEMS.md#f-03--modding)).

Le Job `assets` lit aussi les `assets.toml` de ces mods : il télécharge, vérifie et convertit leurs assets, et les range dans la même publication que ceux du jeu, avec leurs crédits. L'identifiant de la publication dépend alors aussi de `mods.liste` et de `mods.revision`, à changer avec les assets d'un mod installé.

Commandes complètes : [README de beta1-helm](https://github.com/labatailledefrance/beta1-helm/blob/main/README.md). Une mise à jour du serveur garde la partie si elle lit le même monde (H-01).

### Météo

Un **CronJob `meteo`** récupère toutes les heures les prévisions ouvertes de Météo-France (AROME en métropole, moyenné au dixième de degré, ARPEGE 0,25° ailleurs et en altitude, tous deux du même run ; sans jeton, environ 900 Mo par run ; il sort en 443 comme les Jobs de données ; format v2 du 2026-12-17 : nébulosité par couches et vent en altitude en plus, la chaîne, `beta1-common`, le serveur et le client suivant ensemble) et les écrit sur une PVC (`meteo.bin`, `chaine meteo` de `beta1-datachain`) ; le serveur les ingère à un tick fixé, comme un ordre, et les garde dans l'instantané. Une panne de l'API ne bloque rien : la dernière prévision reste ([A-11](../OPEN-PROBLEMS.md#a-11--météo-et-marées)).

### Télémétrie

Le serveur exporte ses journaux, ses métriques et les traces de ses ticks lents en OpenTelemetry (OTLP HTTP) quand `server.otel.actif` est vrai ; il est **éteint par défaut**. La destination est celle des variables `OTEL_*` de `server.otel.env`, au choix de l'administrateur ([H-08](../OPEN-PROBLEMS.md#h-08--observabilité-du-serveur)).

Sur srv, la destination est **SigNoz**, dans le namespace `signoz`, installé par son propre chart avec les valeurs de `beta1-helm/observabilite/`. Ses NetworkPolicies et la sortie de chaque monde vers son collecteur (`sortie-otel.yaml`) sont appliquées à la main : le chart `game` ferme toutes les sorties. SigNoz est exposé sur https://signoz.labatailledefrance.fr par Traefik (HTTPS, débit limité, plus serré sur la connexion) ; seule l'interface l'est, le collecteur reste fermé. Son compte d'administration est tenu par sa configuration, le mot de passe dans un Secret. Le choix *environnement* des tableaux de bord (`deployment.environment.name`) sépare les mondes ; il n'y a plus que la prod depuis la suppression de la preprod.

Chaque ligne du journal porte l'heure et le **tick** ; le numéro de l'entité dont elle parle est dans le champ `numero`, un joueur n'y a qu'un pseudonyme du jour. Le niveau se règle par `RUST_LOG` ou, sans redémarrer le serveur, par `server.journal.filtre` du chart `game` : `info,beta1_server::sante=debug` suit un seul domaine de près. Le fichier que donne `LBDF_JOURNAL_SUIVI` contient les numéros des entités à suivre : le journal dit alors tout ce qui change chez elles, tick par tick.

Pour savoir quel système coûte, démarrer le serveur avec `--profilage` : le temps de chacun va au bilan des ticks du journal, aux métriques et aux traces.

Écrire une ligne de journal : une phrase courte, ses valeurs en champs (`info!(numero, "avion : piste accordée")`), pas le tick, déjà en tête de ligne. `info` : ce qui arrive rarement et compte pour la partie ; `debug` : ce qui revient sans cesse.

## Contribuer

Fork, branche, `git commit -s -S`, PR vers `main`, CI verte : le détail est dans [CONTRIBUTING.md](https://github.com/labatailledefrance/.github/blob/main/CONTRIBUTING.md), les vulnérabilités se signalent selon [SECURITY.md](https://github.com/labatailledefrance/.github/blob/main/SECURITY.md).
