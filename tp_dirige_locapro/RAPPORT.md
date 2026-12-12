# Rapport · Projet TP dirigé LocaPro

**Étudiant :** <login>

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
| 7 | Assemblage | | | |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) :

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?
- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?

## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?
- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?
- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?
- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | | | | |
| Catalogue des équipements | | | | |
| Panier | | | | |
| Cache des fiches, équipements les plus loués | | | | |
| Historique de navigation | | | | |
| Recommandations | | | | |
| Recherche (mots et sens) | | | | |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**
