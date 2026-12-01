# MaCave — Gestion collaborative d'une cave à vin

Application web multi-utilisateurs développée en **Python avec Flask** et **MariaDB** permettant aux amateurs de vin de gérer leur stock privé de bouteilles, d'organiser leurs étagères et de partager leurs évaluations au sein d'une communauté[cite: 1, 5].

Projet réalisé dans le cadre de l'UE **ETRS711** (Conception et Programmation Orientée Objet)[cite: 1].

---

## Sommaire

1. [Fonctionnalités principales](#fonctionnalités-principales)
2. [Architecture du dépôt et organisation du code](#architecture-du-dépôt-et-organisation-du-code)
3. [Modèle relationnel et règles de gestion](#modèle-relationnel-et-règles-de-gestion)
4. [Persistance des données et cycle de vie](#persistance-des-données-et-cycle-de-vie)
5. [Diagrammes UML (Mermaid)](#diagrammes-uml-mermaid)
6. [Installation et lancement avec uv](#installation-et-lancement-avec-uv)
7. [Lancement avec Docker (recommandé)](#lancement-avec-docker-recommandé)
8. [Qualité de code (Ruff) et Tests automatisés (pytest)](#qualité-de-code-ruff-et-tests-automatisés-pytest)
9. [Jeu de démonstration](#jeu-de-démonstration)
10. [Limites et perspectives](#limites-et-perspectives)

---

## Fonctionnalités principales

* **Comptes et sécurité :** Inscription, authentification par session Flask, hachage sécurisé des mots de passe (`werkzeug.security`) et contrôles d'accès stricts côté serveur (isolation totale des caves privées)[cite: 2].
* **Gestion de cave & étagères :** Création, modification et suppression contrôlée d'étagères (capacité max, taux d'occupation, interdiction de suppression si non vide)[cite: 2].
* **Gestion du stock (Bouteilles) :**
  * Distinction formelle entre une **référence de vin** (partagée au catalogue) et les **exemplaires physiques** (bouteilles privées)[cite: 3].
  * Ajout par lot d'exemplaires avec garantie d'atomicité (tout ou rien)[cite: 3].
  * Déplacement de bouteilles entre étagères sous contrainte de capacité[cite: 3].
  * Retrait définitif du stock ou archivage après dégustation[cite: 3, 4].
* **Communauté & Évaluations :**
  * Enregistrement de notes (0 à 20) et commentaires lors de l'archivage[cite: 4].
  * Calcul dynamique de la note moyenne communautaire (affichage explicite « Non évalué » si aucune note)[cite: 4].
  * Modification restreinte à l'auteur de l'évaluation[cite: 4].
* **Tableau de bord personnel :** Nombre de bouteilles, nombre de références distinctes, **nombre d'étagères**, occupation globale et valeur totale financière du stock (avec gestion explicite sans étagère pour éviter la division par zéro)[cite: 4].
* **Interface web enrichie :**
  * **Inventaire visuel** avec cartes de vins et filtres (recherche, type, région).
  * **Tri dynamique** de l'inventaire par domaine, cuvée, type, millésime, région, prix, note moyenne ou date d'ajout.
  * **Fiches de vins détaillées** avec notes communautaires en évidence et **conseils & accords mets-vins**.
  * **Système de notation complet** : saisie de notes 0-20, commentaires de dégustation, modification de ses propres évaluations.
  * **Historique des dégustations** avec toutes les bouteilles archivées, triables par date, note, domaine ou millésime.
  * **Catalogue amélioré** avec affichage des notes moyennes et nombre d'évaluations.
* **Gestion du profil :**
  * Modification du nom d'utilisateur, de l'email et du mot de passe.
  * Validation des unicités et sécurité des mots de passe (hachage).

---


## Architecture du dépôt et organisation du code

Le projet est hébergé dans le répertoire `MaCave` et s'appuie sur le layout standard `src/` géré par `uv`[cite: 5, 6] :

```text
ETRS711_MaCave/
├── README.md              # Présentation générale du dépôt
└── MaCave/                # Racine du projet Python
    ├── README.md          # Documentation technique détaillée
    ├── pyproject.toml     # Métadonnées, dépendances et configuration (uv, ruff, pytest)
    ├── uv.lock            # Verrouillage reproductible des versions
    ├── schema_mariadb.sql # Schéma relationnel MariaDB avec contraintes d'intégrité
    ├── init_db.py         # Script d'initialisation de la base locale
    ├── seed.py            # Jeu de démonstration multi-comptes
    ├── src/
    │   └── macave/
    │       ├── __init__.py    # Factory de l'application Flask (create_app)
    │       ├── app.py         # Point d'entrée exécutable local
    │       ├── db.py          # Gestion du cycle de vie MariaDB (g.db)
    │       ├── models/        # Entités POO métier
    │       │   ├── __init__.py
    │       │   ├── bouteille.py
    │       │   ├── cave.py
    │       │   ├── enums.py       # Énumérations (StatutBouteille)
    │       │   ├── etagere.py
    │       │   ├── evaluation.py
    │       │   ├── utilisateur.py
    │       │   └── vin.py
    │       ├── services/      # Logique métier et transactions (hors HTTP)
    │       │   ├── __init__.py
    │       │   ├── auth_service.py
    │       │   └── stock_service.py
    │       ├── routes/        # Contrôleurs web Flask (blueprints)
    │       │   ├── __init__.py
    │       │   ├── auth_routes.py
    │       │   ├── catalogue_routes.py
    │       │   ├── cave_routes.py
    │       │   ├── inventaire_routes.py  # Routes d'inventaire et notation
    │       │   └── profil_routes.py      # Gestion du profil utilisateur
    │       ├── static/        # Feuilles de style CSS
    │       └── templates/     # Vues HTML Jinja2
    │           ├── base.html
    │           ├── auth/
    │           ├── cave/
    │           ├── catalogue/
    │           └── inventaire/  # Templates d'inventaire
    └── tests/                 # Tests unitaires et d'intégration
        ├── __init__.py
        ├── conftest.py        # Fixtures pytest (base MariaDB de test)
        ├── test_metier.py     # Couverture des scénarios R1 à R12
        └── test_services.py   # Tests des services métier (stock_service, auth_service)
```

---

## Modèle relationnel et règles de gestion

* **R1 (Confidentialité) :** Le stock, les étagères, les prix d'achat et les dates d'entrée sont privés[cite: 2]. Le catalogue de vins et les avis de dégustation sont partagés[cite: 2].
* **R2 & R3 (Étagères) :** Les noms d'étagères sont uniques au sein d'une cave[cite: 2]. L'occupation ne dépasse jamais la capacité maximale[cite: 2].
* **R4 & R5 (Intégrité des étagères) :** La capacité est incompressible sous l'occupation actuelle[cite: 2]. Une étagère contenant des bouteilles ne peut pas être supprimée[cite: 2].
* **R6 & R7 (Stock & Atomicité) :** L'ajout de plusieurs exemplaires ou le déplacement de bouteilles est transactionnel (tout réussit ou rien n'est modifié)[cite: 2, 3].
* **R8 (Cycle de vie) :** Une bouteille archivée libère son emplacement sur l'étagère et passe dans l'historique[cite: 4]. Impossible d'archiver ou de retirer une bouteille déjà archivée[cite: 4].
* **R9 à R12 (Évaluations) :** Moyenne arithmétique calculée uniquement sur les dégustations enregistrées[cite: 4]. Chaque dégustation a le même poids[cite: 4]. Seul l'auteur peut modifier son évaluation[cite: 4].

---

## Persistance des données et cycle de vie

* **Environnement Docker (MariaDB) :** L'application utilise MariaDB en conteneur pour la persistance (voir [docker-compose.yml](MaCave/docker-compose.yml)). Les données sont stockées dans un volume Docker persistant.
* **Idempotence :** Le schéma s'appuie sur `CREATE TABLE IF NOT EXISTS` pour éviter d'altérer les enregistrements existants au redémarrage.
* **Clés étrangères :** Les contraintes de clés étrangères sont activées nativement dans MariaDB.
* **Environnement de test isolé :** La suite de tests tourne sur une base de test isolée, évitant tout impact sur la base de développement.

---

## Diagrammes UML (Mermaid)

### 1. Diagramme de classes métier

```mermaid
classDiagram
    direction LR

    class Utilisateur {
        -int id
        -string username
        -string email
        -string password_hash
        +verifier_mot_de_passe(mdp) bool
    }

    class Cave {
        -int id
        -int utilisateur_id
        +calculer_valeur_totale() float
        +calculer_occupation_globale() float
        +get_etagere_par_nom(nom) Etagere
        +supprimer_etagere(etagere_id) bool
    }

    class Etagere {
        -int id
        -string nom
        -int capacite_max
        -list[Bouteille] bouteilles
        +get_occupation() int
        +get_places_disponibles() int
        +peut_accueillir(nb) bool
        +modifier_capacite(nouvelle_capacite) bool
        +ajouter_bouteille(bouteille) bool
        +retirer_bouteille(bouteille) bool
    }

    class Vin {
        -int id
        -string domaine
        -string cuvee
        -string type_vin
        -int millesime
        -string region
        -string description
        -list[Evaluation] evaluations
        +calculer_note_moyenne() float | None
        +get_note_affichage() str
    }

    class Bouteille {
        -int id
        -int vin_id
        -int cave_id
        -int etagere_id
        -float prix_achat
        -date date_ajout
        -date date_sortie
        -StatutBouteille statut
        +deplacer(nouvelle_etagere) bool
        +archiver(evaluation: Evaluation) bool
    }

    class Evaluation {
        -int id
        -int utilisateur_id
        -int vin_id
        -int bouteille_id
        -int note
        -string commentaire
        -date date_degustation
        +modifier(note, commentaire) void
    }

    class StatutBouteille {
        <<enumeration>>
        EN_STOCK
        ARCHIVEE
    }

    Utilisateur "1" *-- "1" Cave : possede
    Cave "1" *-- "0..*" Etagere : contient
    Etagere "1" *-- "0..*" Bouteille : stocke
    Vin "1" <-- "0..*" Bouteille : reference
    Utilisateur "1" <-- "0..*" Evaluation : redige
    Vin "1" *-- "0..*" Evaluation : recoit
    Bouteille "1" -- "0..1" Evaluation : evaluee lors de
    Bouteille "1" --> "1" StatutBouteille : a
```

### 2. Diagramme de cas d'utilisation

```mermaid
flowchart LR
    User([Utilisateur Authentifié])

    subgraph Compte [Gestion du Compte]
        UC_Auth([Se connecter / déconnecter])
        UC_Profil([Modifier son profil])
    end

    subgraph CavePrivee [Cave & Stock Privé]
        UC_Dash([Consulter le tableau de bord])
        UC_Etagere([Gérer les étagères])
        UC_Ajout([Ajouter un lot de bouteilles])
        UC_Deplacer([Déplacer une bouteille])
        UC_Retrait([Retirer définitivement])
        UC_Archiver([Archiver après dégustation])
    end

    subgraph CataloguePartage [Catalogue Communautaire]
        UC_Ref([Créer / rechercher une référence])
        UC_Consult([Consulter fiches et notes])
        UC_Eval([Enregistrer une évaluation])
        UC_ModifEval([Modifier son évaluation])
    end

    User --> UC_Auth
    User --> UC_Profil
    User --> UC_Dash
    User --> UC_Etagere
    User --> UC_Ajout
    User --> UC_Deplacer
    User --> UC_Retrait
    User --> UC_Archiver
    User --> UC_Ref
    User --> UC_Consult
    User --> UC_ModifEval

    UC_Ajout -.->|include| UC_Ref
    UC_Archiver -.->|include| UC_Eval
```

### 3. Diagramme d'activité : Archivage d'une bouteille

```mermaid
flowchart LR
    Start((●)) --> Saisie[Saisir note 0-20 & commentaire]
    Saisie --> VerifStatut{Bouteille en stock ?}

    VerifStatut -- Non (déjà archivée) --> ErrArchivage[Refus : déjà archivée]
    ErrArchivage --> EndFail((◎))

    VerifStatut -- Oui --> VerifProprio{Propriétaire légitime ?}
    
    VerifProprio -- Non --> ErrAuth[Refus : accès non autorisé]
    ErrAuth --> EndFail

    VerifProprio -- Oui --> ValidNote{Note valide 0-20 ?}

    ValidNote -- Non --> ErrNote[Refus : note hors limites]
    ErrNote --> EndFail

    ValidNote -- Oui --> TxBegin[Ouvrir transaction BD]
    
    TxBegin --> MAJStock[Mettre à jour statut = ARCHIVEE & date sortie]
    MAJStock --> LibereEtagere[Retirer bouteille de l'étagère]
    LibereEtagere --> SaveEval[Créer évaluation liée au vin et à l'utilisateur]
    SaveEval --> TxCommit[Valider transaction BD]
    
    TxCommit --> RecalculMoyenne[Actualiser note moyenne communautaire]
    RecalculMoyenne --> EndSuccess((◎))
```

### 4. Diagramme de séquence — Archivage et Évaluation

```mermaid
sequenceDiagram
    autonumber
    participant UI as :FenetreArchivage
    participant ctrl as :CaveController
    participant b as :Bouteille
    participant e as :Etagere
    participant v as :Vin

    UI->>ctrl: archiverBouteille(bouteilleId, note, commentaire)
    activate ctrl

    ctrl->>b: getStatut()
    activate b
    b-->>ctrl: statut
    deactivate b

    alt [statut == EN_STOCK]
        ctrl->>b: archiver(note, commentaire)
        activate b

        b->>e: retirerBouteille(this)
        activate e
        e-->>b: ok
        deactivate e

        create participant eval as :Evaluation
        b->>eval: new(utilisateur, vin, this, note, commentaire)
        activate eval
        eval-->>b: eval
        deactivate eval

        b->>v: notifierNouvelleEvaluation(eval)
        activate v
        v->>v: recalculerMoyenne()
        v-->>b: ok
        deactivate v

        b-->>ctrl: ok
        deactivate b

        ctrl-->>UI: afficherConfirmation()
    else [statut == ARCHIVEE]
        ctrl-->>UI: afficherErreur("Bouteille deja archivee")
    end
    deactivate ctrl
```

---

## Installation et lancement avec uv

### Prérequis
* Python 3.10+
* `uv` installé (`curl -LsSf https://astral.sh/uv/install.sh | sh` ou via Homebrew)
* Git

### 1. Se positionner dans le répertoire du projet et synchroniser

```bash
cd MaCave

# Crée l'environnement virtuel local et installe les dépendances
uv sync
```

### 2. Initialiser la base de données MariaDB

```bash
docker compose up -d db
uv run python init_db.py
```

### 3. Charger le jeu de données de démonstration

```bash
uv run python seed.py
```

### 4. Lancer l'application web

```bash
uv run python src/macave/app.py
```
Accéder ensuite à l'interface dans le navigateur : `http://127.0.0.1:5000`

---

## Lancement avec Docker (recommandé)

Si vous ne souhaitez pas installer Python ni `uv` sur votre machine, vous pouvez lancer l'application dans un conteneur Docker. Cela garantit un environnement complètement reproductible et totalement indépendant de votre système hôte.

### Prérequis
* [Docker Engine](https://docs.docker.com/engine/install/)
* [Docker Compose](https://docs.docker.com/compose/install/) (généralement inclus avec Docker Desktop)

### 1. Construire l'image et démarrer le conteneur

Depuis la racine du projet (dossier `MaCave/`) :

```bash
cd MaCave

# Construction de l'image + initialisation auto de la base
docker compose up --build -d
```

Cette commande :
* Construit l'image Docker avec Python 3.12 et les dépendances verrouillées (`uv.lock`).
* Crée un dossier local `MaCave/data/` contenant la base **MariaDB** persistante.
* Lance l'application **Flask** avec son serveur intégré sur le port `5000`.
* Peuple automatiquement la base avec le jeu de démonstration (`seed.py`) si la base n'existe pas encore.

### 2. Accéder à l'application

Ouvrez votre navigateur à l'adresse :  
👉 `http://localhost:5000`

### 3. Commandes utiles

```bash
# Voir les logs en temps réel
docker compose logs -f macave

# Arrêter le conteneur (les données dans /data sont conservées)
docker compose down

# Reconstruire complètement après une modification du code
docker compose up --build -d

# Supprimer le volume de données (⚠️ supprime la base MariaDB)
rm -rf data/
```

### 4. Personnalisation

Vous pouvez modifier les variables d'environnement dans le fichier `docker-compose.yml` :

```yaml
environment:
  - SECRET_KEY=votre-cle-ultra-secrete
  - FLASK_DEBUG=false      # Mettre à true pour le débogage
  - FLASK_HOST=0.0.0.0     # Interface d'écoute
  - FLASK_PORT=5000        # Port d'écoute
```

---

## Qualité de code (Ruff) et Tests automatisés (pytest)

Les commandes s'exécutent depuis le dossier `MaCave/` :

### 1. Linting et formatage avec Ruff

```bash
# Vérification du code
uv run ruff check .

# Application des corrections automatiques
uv run ruff check --fix .

# Formatage selon les conventions PEP 8
uv run ruff format .
```

### 2. Tests automatisés avec pytest

La suite de tests vérifie l'ensemble des règles métier exigées par le sujet[cite: 6] :
* Capacité max et atomicité de l'ajout par lot (R3, R7)[cite: 2, 3, 6].
* Déplacement de bouteille et mise à jour des étagères (R7)[cite: 3, 6].
* Retrait d'un exemplaire laissant le reste intact (R6)[cite: 3, 6].
* Archivage avec évaluation et interdiction de ré-archivage (R8)[cite: 4, 6].
* Calcul exact de la note moyenne et mention « Non évalué » (R9, R10)[cite: 4, 6].
* Isolation stricte des données privées entre utilisateurs (R1)[cite: 2, 6].

Exécuter les tests en mode verbeux :

```bash
uv run pytest -v
```

Exécuter les tests avec rapport de couverture :

```bash
uv run pytest -v --cov=macave
```

---

## Jeu de démonstration

Le script `seed.py` initialise automatiquement deux comptes pour vérifier le comportement multi-utilisateurs[cite: 6] :

| Utilisateur | Identifiant | Mot de passe | Données de départ |
| :--- | :--- | :--- | :--- |
| **Alice** | `alice` | `password123` | Étagères « Bordeaux » (cap. 10) et « Bourgogne » (cap. 6), 5 × Montelena + 3 × Margaux en stock, 1 bouteille archivée (note 16/20)[cite: 6]. |
| **Bob** | `bob` | `password123` | Étagère « Cave Principale » (cap. 12), 2 × Montelena + 1 × Margaux en stock, 1 bouteille archivée (note 14/20)[cite: 6]. |

* **Moyenne partagée :** Sur la référence *Château Montelena*, la note communautaire affiche `15.0 / 20`[cite: 3, 4, 6].
* **Isolation :** Connecté en tant que Bob, le stock et les étagères d'Alice restent inaccessibles par navigation ou accès direct d'URL[cite: 2, 6].

---

## Limites et perspectives

* **Interface enrichie :** Inventaire visuel avec filtres, système de notation complet, conseils & accords mets-vins.
* **Perspectives :** 
  * Export CSV/PDF de l'inventaire personnel
  * Statistiques personnelles de dégustation
  * Comparaison de vos notes avec la moyenne communautaire
  * Gestion des photos des vins (upload ou URL)