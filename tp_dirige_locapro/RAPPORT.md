# Rapport · Projet TP dirigé LocaPro

**Étudiant :** giovanna

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | table large : cases vides (%) : 82,1 ; jointures en EAV pour 3 critères : 3 | La variété d'équipements entraîne un grand nombre de cellules vides dans une table large ; en revanche, avec un modèle EAV, il faut plusieurs jointures (et des conversions de type) pour filtrer les critères, ce qui complexifie les requêtes. | MongoDB répond à cette limite en stockant des documents : un seul document regroupe les attributs propres à l'équipement concerné |
| 2 | MongoDB | location naïve : locations confirmées pour 10 unités : 50 ; location atomique : locations confirmées pour 10 unités : 10 ; lecture d'une fiche, 1 client, p95 (ms) : 1.398 ; lecture d'une fiche, 16 clients, p95 (ms) : 13.014 ; lecture d'une fiche, 16 clients, débit (par s) : 3079 | Avec plus de clients simultanés, la latence (p95) augmente en raison d'une parallélisation limitée et de la concurrence, ce qui crée des processus en attente. | Redis permet d'ajouter un cache en mémoire pour éviter les lectures répétitives des mêmes fiches populaires et gérer efficacement des données éphémères (comme les paniers). |
| 3 | Redis | fiche depuis MongoDB, 16 clients, p95 (ms) : 10.943 ; fiche depuis le cache, 16 clients, p95 (ms) : 4.937 ; fiche depuis MongoDB, 16 clients, débit (par s) : 3674 ; fiche depuis le cache, 16 clients, débit (par s) : 8071 ; durée d'affichage d'un tarif périmé (s), cache de 10 s : 10.0 ; octets par événement dans Redis : 38 ; un an d'historique en mémoire (Go) : 413 | Tout doit tenir en mémoire vive sur une seule machine (413 Go estimés sur un an pour 8 Go de RAM), un cache peut servir une valeur périmée (10.0 s), et une chute de la machine menace les données en mémoire. | Cassandra permet de répartir et stocker de gros volumes d'historique de façon distribuée et tolérante aux pannes sur plusieurs nœuds. |
| 4 | Cassandra | débit d'écriture : 1464 evt/s ; 20 dernières pages d'un client : 2,002 ms ; requête hors clé (`ALLOW FILTERING`) : 180,027 ms ; panne 1/3 nœud : `QUORUM` répond (6,608 ms), `ALL` échoue (`Unavailable`) | Modélisation rigide orientée par requête sans jointure : toute requête sur une autre clé impose de dupliquer les données dans une nouvelle table ou de subir un balayage coûteux (`ALLOW FILTERING`), ce qui complique les requêtes relationnelles multi-étapes. | Neo4j répond à cette limite en modélisant les entités et leurs relations comme un graphe, permettant de traverser directement les liens entre clients et équipements sans jointures ni duplication de tables. |
| 5 | Neo4j | 2 sauts : Cypher 5,209 ms vs SQL 93,879 ms ; 3 sauts : Cypher 71,585 ms vs SQL 2988,12 ms ; 21 équipements « terrasse » sur 50 trouvés par le nom ; 337 équipements « terrasse » introuvables par le nom | Le graphe ne trouve que ce qui est relié ou nommé : une recherche par mot-clé "ponceuse" rate 337 équipements liés à  "terrasse"  sans ce terme dans le nom, et il ne saisit pas le sens ni ce qui n'est pas relié | Une base vectorielle permet de rechercher par similarité sémantique au-delà des mots exacts et des liens explicites du graphe |
| 6 | pgvector | ef_search = 320 ; rappel@10 : 0,812 ; MRR sens (mots-clés : 0,5 ; intention : 0,52 ; référence : 0,04) ; MRR fusion (mots-clés : 1,0 ; intention : 0,75 ; référence : 0,81) | L'index HNSW est approché et la recherche par le sens échoue sur les références exactes (ex.:"KT-218") qui n'ont pas de sens sémantique propre, tandis que la recherche textuelle reste plus forte seule sur les références et mots-clés. | L'assemblage permet de combiner les forces complémentaires des différentes approches et bases selon la nature de chaque donnée et requête. |
| 7 | Assemblage | location directe : 19,218 ms (panne graphe : 7/20 erreurs client, 7 incohérences) ; location fiable : 28,66 ms (panne graphe : 0/20 erreurs client, 7 événements en attente, 34 incohérences avant rattrapage, 0 après rattrapage en 129,6 ms) | Aucune transaction atomique ne couvre quatre bases hétérogènes : une panne partielle laisse les bases en désaccord ou renvoie une erreur au client alors que sa réservation est validée dans PostgreSQL ; la boîte d'envoi apporte un surcoût (28,66 ms vs 19,218 ms) et une cohérence seulement à terme. | L'architecture finale répartit chaque donnée dans la base la plus adaptée tout en gardant PostgreSQL comme source de vérité et la boîte d'envoi idempotente comme lien fiable entre les bases. |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) : Linux local, Intel Core i5-7200U (4 cœurs logiques), ~7,5 Go de RAM, bases Docker Compose (Redis max 1 Go, Neo4j heap 1 Go, Cassandra 3 nœuds × 768 Mo), Python 3.14 (venv) ; mesures jusqu'à 16 clients (cache), 50 clients (réservations) et 64 écrivains (Cassandra).

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?
  Tous les couples vérifiant $R + W > N$ (donc $R + W \ge 4$), par exemple `(R=2, W=2)` (`QUORUM`/`QUORUM`), `(R=1, W=3)` (`ONE`/`ALL`) ou `(R=3, W=1)` (`ALL`/`ONE`).
- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?
  Avec $N = 3$, `QUORUM` nécessite $\lfloor 3/2 \rfloor + 1 = 2$ nœuds, ce qui reste possible avec 2 nœuds sur 3 en service (6,608 ms), alors que `ALL` exige les 3 nœuds et échoue (`Unavailable`) dès la panne d'un seul nœud.

## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?
  PostgreSQL fait foi pour le stock (`parc7`) et garantit en ACID qu'aucune surréservation n'est acceptée. Écrire dans `a_propager` dans la même transaction assure qu'une réservation validée génère toujours un événement, et qu'un refus (rollback) n'en crée jamais.
- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?
  En location directe : 7 erreurs vues sur 20 côté client et 7 incohérences persistantes après le retour du graphe. En location fiable : 0 erreur vue sur 20 côté client ; 34 incohérences temporaires pendant la panne (7 événements en attente), puis 0 incohérence après `propager()` (rattrapage en 129,6 ms).
- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?
  La suppression du cache Redis (`DEL`) est naturellement idempotente ; le classement Redis utilise un ensemble de déduplication (`SADD` sur `reservation_id:equipement_id` avant `ZINCRBY`) ; Cassandra effectue un *upsert* sur la clé primaire `((client_id), reservation_id, equipement_id)` ; Neo4j utilise `MERGE` sur la relation `A_LOUE`. Sans cela, un rejeu compterait plusieurs fois les quantités dans Redis et dupliquerait les relations dans Neo4j.
- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?
  Elle garantit la cohérence à terme (toute réservation validée finira par être propagée sans perte ni doublon), mais ne garantit pas la cohérence immédiate : tant que la panne dure et que `propager()` n'a pas rejoué les événements, les recommandations et classements ignorent les dernières locations. Une transaction distribuée (2PC) sur quatre bases bloquerait toute location dès qu'une base secondaire (ex. Neo4j) tombe et dégraderait fortement la latence.

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | PostgreSQL | 1 nœud (réplica synchrone recommandé en prod) | ACID strict (transactions, zéro surréservation) | 10 locations confirmées pour 10 unités avec 50 clients simultanés (0 surréservation) |
| Catalogue des équipements | MongoDB | 1 nœud (replica set à 3 nœuds en prod) | Atomicité par document, schéma flexible | 0 % de cases vides (vs 82,1 % en table large SQL) ; 10/10 en location atomique ; p95 = 1,398 ms (1 client) |
| Panier | Redis | 1 nœud en mémoire | Faible latence, expiration automatique (TTL 30 min) | Accès en mémoire sous-milliseconde et suppression auto après 1 800 s d'inactivité |
| Cache des fiches, équipements les plus loués | Redis | 1 nœud en mémoire | Cohérence à terme (invalidation à la location + TTL 60 s) | À 16 clients : débit 8 071/s (vs 3 674/s MongoDB) et p95 4,937 ms (vs 10,943 ms) ; tarif périmé borné (10,0 s pour TTL=10 s) |
| Historique de navigation | Cassandra | 3 nœuds ($N = 3$) | Haute disponibilité, tolérance aux pannes (`QUORUM`, $R+W > N$) | Redis demanderait 413 Go de RAM/an (38 o/evt) ; Cassandra écrit à 1 464 evt/s, lit en 2,002 ms et survit à 1/3 nœud en panne (`QUORUM` : 6,608 ms) |
| Recommandations | Neo4j | 1 nœud | Cohérence à terme (boîte d'envoi + `MERGE` idempotent) | 2 sauts : 5,209 ms (vs 93,879 ms SQL) ; 3 sauts : 71,585 ms (vs 2 988,12 ms) ; 0 erreur client en panne grâce au rattrapage (129,6 ms) |
| Recherche (mots et sens) | pgvector (PostgreSQL) | 1 nœud (index HNSW + texte SQL) | Recherche vectorielle approchée + fusion RRF avec mots-clés | Le graphe manque 337 équipements « terrasse » ; fusion RRF (`ef_search=320`, rappel@10=0,812) : MRR 1,0 (mots-clés), 0,75 (intention), 0,81 (référence) |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**
La mémoire de Redis (1 Go max) et les bases sur nœud unique (PostgreSQL pour les lignes chaudes du parc et la table `a_propager`, Neo4j et MongoDB) satureraient avant Cassandra, qui scale horizontalement par hachage de `client_id`. En particulier, la contention transactionnelle sur les équipements très demandés dans `parc7` et le rattrapage séquentiel d'une `a_propager` volumineuse augmenteraient fortement la latence.
