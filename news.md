# Actualité technique des bases de données — 2026-12-14

Semaine calme côté versions majeures (après re:Invent et PG 19), mais chargée côté **sécurité** : Patch Tuesday SQL Server massif, correctifs Redis/Valkey.

## 🔴 SQL Server : Patch Tuesday du 8 déc., ~100+ CVE

Microsoft a publié des **mises à jour de sécurité GDR pour SQL Server 2017 à 2025** le 8 décembre.

| Version | KB |
|---|---|
| SQL Server 2025 | KB5136058 |
| SQL Server 2022 | KB5136059 |
| SQL Server 2019 | KB5136061 |
| SQL Server 2017 | KB5136063 |

- **Volume inhabituel** : environ **109 CVE** au total selon une analyse tierce (102 à 103 pour la seule 2025 selon d'autres trackers). Les chiffres varient d'une source à l'autre.
- Les plus graves sont dans les pages KB : **exécution de code à distance** (CVE-2026-134137), **élévation de privilèges** (CVE-2026-118111), **déni de service** (CVE-2026-133395). Aucune exploitation active signalée.
- **CVE-2026-58648** (déni de service accessible à un compte peu privilégié) : premières builds corrigées 17.0.1165.4 (branche GDR 2025) et 16.0.1230.4 (branche GDR 2022). ⚠️ **Choisir le package de sa branche** : un serveur sur la branche CU doit prendre le package « CU + GDR », pas le GDR seul.
- Rappel : la **CU11 de SQL Server 2025** (12 nov., 70 correctifs) corrige entre autres un crash sur les chemins JSON imbriqués à plus de 128 niveaux (le serveur renvoie maintenant une erreur) et une faille d'autorisation dans les métadonnées de la réplication de fusion.
- Azure SQL est patché directement par Microsoft.

## PostgreSQL 19 : pas de 19.1 avant février

- **Aucune 19.1 publiée.** La prochaine mise à jour trimestrielle est prévue le **11 février 2027** (calendrier du projet, rapporté par des sources tierces). Pour la production, attendre cette date reste le choix raisonnable.
- **Services managés** :
  - **Amazon RDS** : PG 19.0 seulement dans le *Database Preview Environment* (depuis le 24 nov.). Les instances y sont **supprimées au bout de 60 jours** et leurs snapshots ne peuvent pas passer en production. Ça sert à tester, pas à migrer.
  - **Azure Database for PostgreSQL** : la maintenance de décembre passe les mineures en 18.7 / 17.12 / 16.16 / 15.20 / 14.25, sans nouvelle fonctionnalité. La **préversion PG 19** arrive dans de nouvelles régions (Canada Central, East US, East US 2, West Central US).
  - **Cloud SQL / AlloyDB** : aucune annonce PG 19 trouvée.
- **Écosystème** : **pgBadger 13.4** et **pg_dbms_job 2.1** (émulation de `DBMS_JOB` d'Oracle) annoncés sur postgresql.org.

## MariaDB 13.1 : attention, c'est une *rolling release*

Précision par rapport au rapport du 30 nov. : **13.1 est GA depuis la 13.1.2 (23 nov.)**, mais c'est une **rolling release** (version à support court). Une fois stable, elle ne reçoit **plus de correctifs**, sauf urgence. La couverture presse de cette semaine (LinuxToday, 8 déc.) le rappelle peu.

- Nouveautés : `DENY` (droits négatifs), opérateurs JSON `->`/`->>`, **partitionnement automatique**, améliorations InnoDB.
- **Pour la production**, la Fondation recommande la **12.3 LTS**. Garder la 13.1 pour tester les nouveautés.
- **13.2** est déjà en release candidate (13.2.1).

## Cache / clé-valeur

- **Valkey 9.2.1** (25–26 nov.) : corrige un **crash avec les IO threads** (une assertion échouait quand des données arrivaient pour un client en cours de fermeture avec une commande partiellement reçue). Pas de CVE. À appliquer si vous activez `io-threads`. Une **9.2.2** est listée au 9 déc. sur la page officielle des releases, mais je n'ai pas trouvé ses notes de version.
- **Redis** : correctifs de sécurité publiés le 8 déc. sur plusieurs branches. La dernière stable est la **8.12.1** (4 déc., selon Wikipedia, non vérifié sur redis.io). Les branches 8.0 / 8.4 / 8.6 arrivent en fin de support (source secondaire) : vérifier la politique de support avant de rester dessus.

## Autres moteurs

- **ClickHouse** : pas encore de 26.12 (attendue fin décembre, au rythme mensuel habituel). La 26.11 en est à **26.11.19.9** (13 déc.), la LTS 26.8 à 26.8.64.6. Ce rythme de patchs est normal pour ClickHouse, mais il confirme qu'il faut passer par une version de patch récente plutôt que la `.1` d'une branche.
- **DuckDB** : **2.0.2 prévue le 13 janvier 2027** (calendrier officiel), **2.1 « Islandica »** au S1 2027. Retour terrain de dbtrail sur une réplique analytique MySQL : 14 requêtes environ **15 % plus rapides** en 2.0 qu'en 1.4, mais **une requête jusqu'à 82 % plus lente**. Rejouer ses requêtes critiques avant de passer de 1.4 à 2.0.
- **MySQL** : pas de nouvelle version cette semaine. Côté écosystème, on voit monter les approches « DuckDB dans MySQL » (ex. `vsql-duckdb` : lire du Parquet sur S3 via une connexion MySQL classique), après l'arrivée de DuckDB dans Athena.
- **CockroachDB** : patch **26.2.13 LTS** (2 déc.). ⚠️ La **maintenance de la 25.2 LTS se termine le 17 déc. 2026**.
- **YugabyteDB** : la **v2024.2 LTS** est sortie de maintenance le **9 déc. 2026**. Migrer vers la 2025.2 LTS (supportée jusqu'à déc. 2027).
- **Oracle** : Autonomous AI Database (Serverless) intègre **APEX 26.2** et permet maintenant de **garder les sauvegardes jusqu'à 60 jours après la suppression d'une base**. Nutanix NDB 2.12 prend en charge **Oracle AI Database 26ai** (instance unique, HA, RAC).
- **Databricks** (déc.) : le **lignage Unity Catalog pour les UDF** est en GA.
- **MongoDB** : aucune annonce technique cette semaine (dernière version majeure : 9.0, fin sept.).

## À retenir pour un DBA

1. **Priorité de la semaine : SQL Server.** Appliquer le GDR du 8 déc. (ou le CU + GDR selon sa branche) sur toutes les instances de 2017 à 2025. Vérifier la build obtenue (`SELECT @@VERSION`) par rapport à la KB.
2. **Fins de support à surveiller** : CockroachDB 25.2 (17 déc.), YugabyteDB 2024.2 (9 déc.), PostgreSQL 14 (depuis le 12 nov.).
3. **MariaDB** : ne pas déployer la 13.1 en production en pensant que c'est une LTS. La LTS est la 12.3.
4. **PG 19** : profiter des préversions RDS/Azure pour tester (`REPACK`, `pg_plan_advice`, comportement sans JIT), et viser la 19.1 (février) pour la production.
5. **Valkey/Redis** : passer en 9.2.1+ si `io-threads` est activé, et appliquer les correctifs Redis du 8 déc.

*Limites : sources consultées uniquement via un moteur de recherche. Le nombre de CVE SQL Server vient d'analyses tierces, pas de Microsoft. Les éléments Valkey 9.2.2, Redis 8.12.1 et la date de PG 19.1 viennent d'une seule source ou d'une source secondaire et sont à vérifier.*

Sources : [KB5136058 — SQL Server 2025 GDR déc. 2026](https://support.microsoft.com/en-us/servicing/sql/sql-server-2025/general-distribution-release/kb5136058-december-2026) · [KB5136059 — SQL Server 2022](https://support.microsoft.com/en-us/servicing/sql/sql-server-2022/general-distribution-release/kb5136059-december-2026) · [KB5136061 — SQL Server 2019](https://support.microsoft.com/en-us/servicing/sql/sql-server-2019/general-distribution-release/kb5136061-december-2026) · [KB5136063 — SQL Server 2017](https://support.microsoft.com/en-us/servicing/sql/sql-server-2017/general-distribution-release/kb5136063-december-2026) · [vinish.dev — 109 CVE](https://vinish.dev/sql-server-december-2026-security-updates-109-cves) · [Senserva — KB5136058](https://senserva.com/kb/5136058.html) · [WindowsForum — CVE-2026-58648](https://windowsforum.com/news/cve-2026-58648-sql-server-denial-of-service-fix-requires-branch-specific-build-checks.456021/) · [SQL Server 2025 CU11](https://support.microsoft.com/en-us/help/5129223) · [SQL Server — dernières mises à jour](https://support.microsoft.com/en-us/servicing/sql/kb321185-download-and-install-latest-updates) · [PG 18.7 / 19 RC2 — annonce](https://www.postgresql.org/about/news/postgresql-187-1712-1616-1520-and-1425-released-3442/) · [PG 19 — notes de version](https://www.postgresql.org/docs/19/release-19.html) · [Voroa — PG 19, calendrier 19.1](https://getvoroa.com/blog/postgresql-19-whats-new/) · [AWS — PG 19.0 en préversion RDS](https://aws.amazon.com/about-aws/whats-new/2026/11/postgresql-19-amazon-rds-database-preview-environment/) · [Azure PostgreSQL — maintenance déc. 2026](https://learn.microsoft.com/en-us/azure/postgresql/release-notes-maintenance/2026-december) · [Azure PostgreSQL — release notes](https://learn.microsoft.com/en-us/azure/postgresql/release-notes/release-notes) · [PostgreSQL — news archive](https://www.postgresql.org/about/newsarchive/) · [MariaDB 13.1 GA — annonce](https://mariadb.com/resources/blog/announcing-mariadb-community-server-13-1-ga/) · [MariaDB 13.1.2 — notes](https://mariadb.com/docs/release-notes/community-server/13.1/13.1.2) · [LinuxToday — MariaDB 13.1](https://www.linuxtoday.com/blog/mariadb-13-1-goes-stable-with-new-database-management-features/) · [Valkey — releases](https://valkey.io/download/releases/) · [newreleases — Valkey 9.2.1](https://newreleases.io/project/github/valkey-io/valkey/release/9.2.1) · [Redis (Wikipedia)](https://en.wikipedia.org/wiki/Redis) · [Layerbase — fin de vie Redis 8.0](https://layerbase.com/blog/redis-8-0-end-of-life) · [ClickHouse (endoflife.date)](https://endoflife.date/clickhouse) · [DuckDB — calendrier](https://duckdb.org/release_calendar) · [VillageSQL — 3 déc. 2026](https://villagesql.com/blog/village-news-mysql-news-events-3-december-2026/) · [CockroachDB (endoflife.date)](https://endoflife.date/cockroachdb) · [YugabyteDB — releases](https://docs.yugabyte.com/stable/releases/ybdb-releases/) · [Oracle Autonomous AI Database — What's New](https://docs.oracle.com/en-us/iaas/autonomous-database-serverless/doc/whats-new-adwc.html) · [Nutanix — Oracle 26ai dans NDB](https://www.nutanix.com/blog/announcing-oracle-ai-database-26ai-support-in-nutanix-database-service) · [Databricks — déc. 2026](https://docs.databricks.com/aws/en/release-notes/product/2026/december)

---

# Actualité technique des bases de données — 2026-12-07

## AWS re:Invent 2026 (30 nov.–4 déc.) : les annonces base de données

### Amazon Athena tourne désormais sur DuckDB (préversion)

Annoncé par Matt Garman le 1er déc., trois mois après le rachat de DuckLabs (la société derrière DuckDB) par Amazon en août.

- **Premier service analytique AWS bâti sur DuckDB.** EMR puis Redshift suivront « au cours de 2027 ».
- **Chiffres AWS** (charges de test non détaillées, à prendre avec prudence) : requêtes **2× plus rapides** qu'Athena engine v3, et **coût divisé par deux** sur les requêtes de plus de 100 Go.
- **Distribution** : l'extension **DuckDB Scales** répartit une requête sur plusieurs serveurs DuckDB puis combine les résultats (dizaines de To en quelques secondes selon AWS). Elle sera **open-sourcée à la GA d'Athena en 2027**.
- Ni tarifs ni régions publiés pour la préversion.
- **Pourquoi ça compte** : un moteur vectorisé mono-nœud devient le cœur d'un service distribué managé. Les requêtes Trino/Presto existantes devront être revalidées (dialecte, fonctions, sémantique des types).

### Aurora (toutes ces fonctions sont en préversion)

- **Branching Aurora PostgreSQL** : copie inscriptible et isolée de la production, en copy-on-write, créée en ~1 min. Pensé pour donner un bac à sable par agent IA, pilotable via le serveur MCP AWS. Pour un DBA, c'est surtout utile pour tester une migration de schéma ou un index sur données réelles sans dupliquer le stockage.
- **Data groups** : plus de 1 000 groupes par cluster, chacun avec **sa propre clé de chiffrement** (multi-tenant isolé cryptographiquement).
- **Database cluster groups** : répartition des données sur plusieurs clusters gérés comme un seul, avec sauvegarde et restauration unifiées. Aurora MySQL d'abord, PostgreSQL « bientôt ».
- **Aurora PostgreSQL → S3 Tables (Iceberg)** : réplication continue de tables choisies vers Iceberg, avec quelques minutes de retard, sans pipeline ETL. Les requêtes analytiques sortent ainsi de la base de production.

### DynamoDB et le reste

- **DynamoDB** : AWS revendique désormais **1 milliard de requêtes/s**. C'est un jalon d'échelle, pas une nouvelle fonctionnalité.
- **Graphes de contexte** gratuits sur Aurora, RDS, DynamoDB, Athena, Redshift et S3 Tables (fonction orientée agents).
- **Aurora DSQL** : aucune annonce trouvée.

## PostgreSQL 19 : premières semaines après la GA (19 nov.)

- **Attendre la 19.1** : Percona (3 déc., billet sur `WAIT FOR LSN`) recommande d'attendre la 19.1, un correctif critique ayant manqué la 19.0. Le même débat a lieu sur Hacker News. Aucune 19.1 annoncée à ce jour.
- **Insertions en masse ~2× plus rapides** d'après les tests du projet, grâce à une refonte des **vérifications de clés étrangères**. Gain direct pour les chargements ETL sur des tables avec FK, sans les désactiver.
- **MD5** : PG 19 émet un **avertissement à chaque connexion MD5 réussie**. MD5, déprécié en 18, sera supprimé dans une version future. Inventorier les rôles encore en MD5 (`SELECT rolname FROM pg_authid WHERE rolpassword LIKE 'md5%';`) et les passer en SCRAM-SHA-256.
- **Écosystème** : **IvorySQL 6.0** (compatibilité Oracle, Highgo) sort le 5 déc. sur base PG 19.0. Les services managés devraient déployer PG 19 de décembre à janvier (prévision, pas un calendrier confirmé).

## ClickHouse 26.11 : le détail des nouveautés

Le rapport précédent n'avait pas trouvé le billet officiel. Le voici résumé (95 fonctionnalités, 364 optimisations, 932 correctifs) :

- **Optimiseur de JOIN par coûts activé par défaut** : l'ordre des jointures est choisi à partir d'estimations de coût. ⚠️ Des plans peuvent changer après la montée de version, à surveiller sur les requêtes multi-jointures.
- **Agrégateur adaptatif** : **1,62× plus rapide** en moyenne avec 64 threads sur 13 requêtes d'agrégation ClickBench.
- **Cache de colonnes étendu au Parquet** (expérimental) : les requêtes répétées sur des fichiers Parquet réutilisent les colonnes déjà désérialisées.
- **`INSERT … RETURNING`**.
- **Quotas basés sur les profile events** : plafonner la consommation de ressources sur un ensemble de requêtes.
- **Format Vortex** (columnar ouvert) en lecture et écriture.
- **Binaires Linux statiques** (musl, x86-64 et ARM64) : plus de dépendance aux bibliothèques de l'hôte.
- Sécurité : la table function `mongodb` refuse désormais certains mécanismes d'authentification sauf réglage explicite.
- Lire la section *Backward Incompatible Changes* avant toute montée de version. La LTS de référence reste la 26.8.

## Autres moteurs

- **DuckDB 2.0.x** : au-delà d'Athena, rappel que la 2.0 (LTS jusqu'à oct. 2027 au moins) apporte un **mode client/serveur** natif (protocole `quack`, instruction `CONNECT`), des triggers, le type `VARIANT`, l'I/O asynchrone et un nouveau format de stockage.
- **Oracle** : mise à jour trimestrielle de novembre : **RU 23.26.4.0.0** (26ai), 21.24 et **19.33**, plus un nouvel Instant Client et une mise à jour du Security Assessment Tool. À intégrer au cycle de patch.
- **Neo4j 2026.11** (déploiement progressif sur Aura) : opérateurs de comparaison temporelle et nouvelle fonction de combinaison de listes en Cypher.
- **MongoDB / SQL Server / MySQL** : pas d'annonce technique notable repérée cette semaine.

## À retenir pour un DBA

1. **PG 19** : mesurer le gain d'insertion en masse sur vos chargements avec FK, mais attendre la **19.1** pour la production. Migrer dès maintenant les comptes MD5 vers SCRAM.
2. **Athena sur DuckDB** : tester en préversion une sélection de requêtes Athena réelles (résultats, coût, latence) avant la GA de 2027.
3. **Aurora branching** : intéressant pour les tests de migration sur données réelles. Vérifier facturation et politique de masquage des données sensibles avant d'ouvrir l'accès à des agents.
4. **ClickHouse 26.11** : l'optimiseur de JOIN par coûts devient le défaut. Comparer les plans (`EXPLAIN`) des requêtes critiques avant et après la montée de version.
5. **Oracle** : appliquer la RU de novembre (19.33 / 23.26.4).

*Limite : sources consultées via moteur de recherche uniquement. Les chiffres de performance d'AWS et de ClickHouse sont ceux des éditeurs, non vérifiés indépendamment. Les fonctions Aurora et Athena/DuckDB sont en préversion.*

Sources : [About Amazon — Athena + DuckDB](https://www.aboutamazon.com/md/news/aws/amazon-athena-duckdb-faster-analytics-queries) · [GeekWire — Athena sur DuckDB](https://geekwire.com/2026/amazons-duckdb-bet-takes-shape-as-aws-rebuilds-athena-data-service-around-the-popular-database) · [The Stack — DuckDB chez AWS](https://www.thestack.technology/why-aws-put-duckdb-at-the-heart-of-its-analytics-databases/) · [iTWire — re:Invent jour 3](https://itwire.com/business-it-news/data/aws-re-invent-2026-day-3-claude-goes-on-premises-aurora-learns-to-branch-and-swami-sivasubramanian-says-agents-are-built-on-data) · [AWS Builder — keynote Data & AI](https://builder.aws.com/content/3MxF6Q3oUMigIelb03zsXYkaIxB/aws-reinvent-2026-data-and-ai-keynote-what-was-announced) · [DEV — keynote Data & AI](https://dev.to/pmamidala/aws-reinvent-2026-data-and-ai-keynote-agent-ready-aurora-duckdb-everywhere-and-aws-context-goes-149d) · [Classmethod — keynote](https://dev.classmethod.jp/en/articles/reinvent-2026-data-and-ai-keynote/) · [AWS Weekly Roundup — DuckLabs](https://aws.amazon.com/blogs/aws/aws-weekly-roundup-welcome-ducklabs-to-the-team-agentic-resource-discovery-ard-and-more-august-31-2026/) · [InfoQ — PG 19](https://www.infoq.com/news/2026/11/postgresql-19-released/) · [PG 19 — annonce](https://postgresql.org/about/news/postgresql-19-released-3449) · [postgresql.org](https://www.postgresql.org/) · [Snowflake — hints PG 19](https://www.snowflake.com/en/blog/engineering/postgres-19-query-plan-hints/) · [ClickHouse 26.11](https://clickhouse.com/blog/clickhouse-release-26-11) · [ClickHouse — changelog 2026](https://clickhouse.com/docs/resources/changelogs/oss/2026) · [Tproger — ClickHouse 26.11](https://tproger.ru/news/clickhouse-26-11-stal-staticheskim-binarnikom-i-smenil-algoritm-j) · [DuckDB 2.0.0](https://duckdb.org/2026/10/21/announcing-duckdb-200) · [Oracle — news nov. 2026](https://blogs.oracle.com/coretec/oracle-database-monthly-news-november-2026-quick-links) · [Neo4j Aura — nov. 2026](https://neo4j-aura.canny.io/changelog/neo4j-aura-database-november-2026)

---

# Actualité technique des bases de données — 2026-11-30

## ⚠️ Correction : MongoDB 9.0 est sorti depuis fin septembre

Les rapports du 16 et du 23 nov. indiquaient « dernière stable MongoDB repérée : 8.3.8 ». C'était faux : **MongoDB 9.0.0 est sorti le 28–29 sept. 2026**, annoncé en même temps qu'Atlas Infinite (mise à l'échelle élastique sur Atlas). La dernière version corrective listée est la 9.0.4 (13 oct., correctifs de CVE).

- **Optimisation / maîtrise des requêtes** :
  - **Plafond mémoire par requête** : par défaut 1 Gio ou 20 % de la mémoire du processus (la valeur la plus élevée). Les grosses agrégations qui saturaient un nœud échouent désormais proprement au lieu de le faire tomber.
  - **`queryKnobs`** via `setQuerySettings` : surcharge de paramètres internes du serveur **par forme de requête** (FCV 9.0 requis). C'est l'équivalent MongoDB de `pg_plan_advice`/`pg_stash_advice`, pour corriger une requête sans toucher l'application.
  - **`maxTimeMS` par forme de requête**, et des query settings qu'on peut passer dans la commande elle-même. En cas de conflit, le réglage stocké au niveau du cluster l'emporte.
  - `$queryStats` couvre maintenant `update`, `insert` et `delete`, pas seulement les lectures.
- **Changements de comportement à tester** :
  - **Validation de tout le BSON entrant par défaut** : un pilote ou un ETL qui produisait du BSON invalide reçoit maintenant des erreurs.
  - **Chemin pointé non résolu = `null`** : un chemin qui ne mène à aucune valeur non nulle est évalué à `null`. Des résultats de requêtes peuvent changer après la montée de version.
  - Nouveau niveau de validation de schéma, et renommage possible des collections time series.
  - Queryable Encryption 9.0 **incompatible** avec la préversion publique de 8.2/8.3.
- **Avis indépendant (Percona)** : « plus une 8.4 qu'une 9.0 », release à **tester et comprendre** plutôt qu'à déployer d'urgence, car des requêtes qui « marchaient » en 8.x peuvent échouer en 9.0.

## PostgreSQL 19 : suites de la GA

- Rappel : GA le 19 nov. (voir le rapport du 23 nov. pour le détail : `REPACK (CONCURRENTLY)`, `pg_plan_advice`, autovacuum parallèle sur les index, JIT désactivé par défaut, `lz4` pour TOAST).
- **PostgreSQL 14 en fin de vie depuis le 12 nov. 2026** : plus aucun correctif, y compris de sécurité. Les parcs encore en 14 ont maintenant le choix entre 18 (mûre, 18.7) et 19 (fonctionnalités, mais en .0).
- **EDB** prend en charge PG 19 depuis le jour de la sortie ; ses builds EDB Postgres Advanced Server 19 sont annoncés pour **février 2027**.
- Rappel : SQL/PGQ (requêtes de graphes), `FOR PORTION OF` (UPDATE/DELETE temporels) et l'activation en ligne des checksums ont été **retirés** en bêta 4. On les attend pour PG 20.

## Autres moteurs

- **ClickHouse 26.11** publiée le 24 nov. (patch 26.11.3.10 selon endoflife.date ; je n'ai pas encore trouvé le billet officiel des nouveautés). La LTS courante reste la **26.8** (support jusqu'au 27 août 2027). Rappel 26.10 : l'**ancien analyseur de requêtes est supprimé**. Les clusters en versions mixtes doivent être mis à niveau avec prudence (planifier des montées de version progressives par shard).
- **MariaDB 13.1.2** (21 nov., source secondaire). Les ajouts de la branche 13.1 qui intéressent un DBA :
  - **`DENY`** (« negative grants ») : on peut enfin retirer un droit précis à un utilisateur qui l'hérite d'un rôle ou d'un grant global.
  - **Adaptive Hash Index InnoDB contrôlable par table**, et statistiques AHI dans `ANALYZE FORMAT=JSON` pour diagnostiquer la contention.
  - Moteur **HEAP/MEMORY** : support de `BLOB`, `TEXT`, `JSON` et `GEOMETRY`. Les tables temporaires internes débordent donc moins vers Aria/disque.
  - Améliorations des opérateurs JSON et de `JSON_TABLE` (portage de requêtes MySQL facilité).
- **MySQL** : le Critical Patch Update Oracle du 17 nov. contient **10 correctifs de sécurité MySQL**, à appliquer sur 8.4.x et 9.7.x LTS. **Aurora MySQL 8.4.12** GA le 20 nov. ; RDS propose 9.7 (LTS) en production et 26.10 (Innovation) en préversion.
- **DuckDB 2.0.x** : après la 2.0.1 (20 nov.), l'écosystème suit. Rappel de la rupture de la 2.0 : le **parseur PEG** est désormais le défaut. L'extension `legacy_parser` permet de revenir à l'ancien parseur dérivé de PostgreSQL en cas de régression de syntaxe, mais elle refuse les nouvelles syntaxes (`INSTALL AND LOAD`…).
- **AWS** : **re:Invent 2026 s'ouvre aujourd'hui (30 nov.–4 déc.)**, les annonces base de données seront dans le prochain rapport. En amont : cache DynamoDB via **ElastiCache Serverless for Valkey** (17 nov.), à comparer à DAX.
- **Percona** : préversion de **PDS**, une plateforme auto-hébergée pour provisionner et gérer des bases (alternative DBaaS on-prem).
- **SQL Server / Oracle** : rien de notable cette semaine. Côté Oracle 26ai, rappel : la mise à jour depuis 23ai se fait par simple RU, sans upgrade. Fonctions côté SQL : `GROUP BY ALL`, type `BOOLEAN`, SQL Firewall.

## À retenir pour un DBA

1. **MongoDB 9.0** : avant toute montée de version, rejouer un échantillon de requêtes de production pour détecter les changements de sémantique (chemins pointés → `null`, rejet de BSON invalide, plafond mémoire de 1 Gio par requête). Garder `queryKnobs`/`maxTimeMS` par forme comme filet de sécurité.
2. **PostgreSQL 14 n'est plus supporté** : passer en priorité vers 18.x. Ne viser 19 que si `REPACK` ou `pg_plan_advice` sont nécessaires, et après la 19.1.
3. **MariaDB 13.1** : `DENY` simplifie les modèles de droits à base de rôles, à intégrer aux audits de sécurité.
4. **Patch Tuesday Oracle** : appliquer le CPU de novembre sur MySQL.
5. **Cette semaine** : surveiller les annonces de re:Invent (Aurora, DSQL, DynamoDB, Valkey).

*Limite : sources consultées via moteur de recherche uniquement. Les éléments marqués « source secondaire » ou non confirmés (contenu de ClickHouse 26.11, MariaDB 13.1.2) sont à vérifier dans les notes officielles. Le contenu MongoDB provient surtout de la documentation officielle et de MongoDB lui-même, avec Percona comme seul regard indépendant.*

Sources : [MongoDB 9.0 — notes de version](https://www.mongodb.com/docs/manual/release-notes/9.0/) · [MongoDB 9.0 — compatibilité](https://www.mongodb.com/docs/manual/release-notes/9.0-compatibility/) · [MongoDB 9.0 — communiqué](https://mongodb.com/company/newsroom/press-releases/mongodb-launches-mongodb-9-0-the-best-version-ever-built-and-atlas-infinite-for-ai-scale-demand) · [Percona — MongoDB 9.0](https://percona.com/blog/mongodb-9-0-more-8-4-than-9-0) · [PG 19 — annonce](https://postgresql.org/about/news/postgresql-19-released-3449) · [Phoronix — PG 19](https://phoronix.com/news/PostgreSQL-19-Released) · [EDB — PG 19 GA](https://enterprisedb.com/press-releases/edb-announces-general-availability-postgresql-19-sovereign-ai-data-systems) · [PG 19 Beta 4](https://postgresql.org/about/news/postgresql-19-beta-4-released-3386) · [ClickHouse (endoflife.date)](https://endoflife.date/clickhouse) · [ClickHouse 26.10](https://clickhouse.com/ja/blog/clickhouse-release-26-10) · [MariaDB (Wikipedia)](https://en.wikipedia.org/wiki/MariaDB) · [MariaDB 13.1 preview](https://mariadb.org/mariadb-13-1-preview-available/) · [MariaDB 13.1 — changements](https://mariadb.com/docs/release-notes/community-server/13.1/mariadb-13.1-changes-and-improvements) · [VillageSQL 13 nov.](https://villagesql.com/blog/village-news-mysql-news-events-13-november-2026/) · [Planet MySQL](https://planet.oursqlcommunity.org/) · [DuckDB 2.0.0](https://duckdb.org/2026/10/21/announcing-duckdb-200) · [DuckDB — parseur PEG](https://duckdb.org/2026/08/20/duckdb-20-peg-parser) · [MotherDuck — newsletter nov. 2026](https://motherduck.com/blog/duckdb-ecosystem-newsletter-november-2026/) · [AWS What's New 2026](https://www.cloud.ameen.guru/aws/2026-whats-new) · [Oracle 26ai — nouveautés](https://docs.oracle.com/en/database/oracle/oracle-database/26/nfcoa/intro_feature_highlights.html)

---

# Actualité technique des bases de données — 2026-11-23

## PostgreSQL 19 est sorti (19 nov. 2026) — GA confirmée

La GA annoncée la semaine dernière a bien eu lieu le jeudi 19 novembre (plus tard que d'habitude : PG 18 était sorti le 25 sept. 2025). Mineures publiées le 12 nov. : 18.7, 17.12, 16.16.

- **Maintenance en ligne** : `REPACK (CONCURRENTLY)` réduit les tables gonflées pendant que lectures et écritures continuent. Une seule commande intégrée remplace `VACUUM FULL`, `CLUSTER` et l'extension `pg_repack`.
- **Stabilité des plans** :
  - `pg_plan_advice` : un langage d'« advice » pour décrire, reproduire et contraindre des choix du planificateur (ordre des jointures, méthodes de scan).
  - `pg_stash_advice` : stocke ces advices par identifiant de requête et les applique automatiquement. On peut ainsi corriger un mauvais plan sans toucher au code applicatif.
  - ⚠️ Selon EDB, ce n'est pas un levier de performance générique : l'outil restreint les plans que le planificateur peut envisager, à réserver aux régressions identifiées.
- **Réplication** : `WAIT FOR LSN` sur un standby (lire ses propres écritures sur un réplica), réplication logique activable sans redémarrage, `ON CONFLICT DO SELECT`.
- **Changements de défauts à anticiper** :
  - **JIT désactivé par défaut** : le modèle de coût qui le déclenchait a été jugé peu fiable. Les charges analytiques lourdes doivent le réactiver explicitement (`jit = on`) après mesure.
  - **`default_toast_compression = lz4`** (si le binaire est compilé avec LZ4) : seules les nouvelles valeurs TOAST sont concernées, les données déjà compressées en pglz restent lisibles.
  - `standard_conforming_strings` est toujours actif et ne peut plus être désactivé côté serveur (source secondaire).
  - Paramètres de taille des verrous à **doubler** pour garder la même capacité (source secondaire, à vérifier dans les notes de version).
  - Authentification **RADIUS supprimée**.
  - Vue `pg_stat_subscription_stats` : `sync_error_count` devient `sync_table_error_count` (scripts de supervision à adapter).
- Rappel PG 18 (sept. 2025), base de nombreux gains actuels : I/O asynchrone (`io_method = worker | io_uring | sync`) jusqu'à 3× sur les lectures depuis le stockage (annonce officielle). Il ne couvre que les lectures : seq scans, bitmap heap scans et VACUUM. Gain surtout sur stockage réseau (EBS…), faible si les données sont en cache.

## Valkey 9.2.0 GA (18–19 nov.)

- **Snapshots sans `fork()`** : fin des pics mémoire liés au copy-on-write pendant les sauvegardes RDB.
- **Compression du trafic de réplication** (LZ4 ou Zstandard).
- **Rôles ACL** : regroupement de règles réutilisables.
- **Sorted sets** : la skiplist des grands ZSET est remplacée par un **B+ tree** adapté au cache CPU (moins de mémoire, plusieurs opérations ordonnées plus rapides).
- Correctifs le même jour : 9.1.4, 9.0.8, 8.1.12, 8.0.13 et 7.2.16 (crash `SORT`/`SORT_RO` sur éléments ≥ 2 Gio, fuites mémoire).
- Adoption : Cloud.gov bascule son ElastiCache de Redis vers Valkey. Migration obligatoire avant le 15 janv. 2027, et Valkey est déjà le moteur par défaut des nouvelles instances.

## Autres moteurs

- **DuckDB** : 2.0.1 publiée le 20 nov. (source secondaire), premier correctif de la LTS 2.0. Rappel sur la 2.0 : nouveau format de stockage **incompatible** avec les versions antérieures (guide de migration fourni). La syntaxe lambda à flèche simple est désactivée par défaut. L'API C est stable pour les extensions (plus de recompilation à chaque version). L'équipe conseillait d'attendre la 2.0.1 pour la production.
- **ClickHouse** : patchs du 21 nov. sur les branches supportées. JSONBench compare désormais **27 moteurs** sur des événements JSON imbriqués. ClickHouse Managed Postgres passe en GA, ClickHouse Security en préversion privée, et le connecteur CDC MongoDB de ClickPipes est en GA depuis le 4 nov.
- **MariaDB** : 12.3.4, 11.8.10, 11.4.14 et 10.11.20 publiées le 16 nov. (sécurité et réplication).
- **MySQL** : Amazon RDS for MySQL 26.10 (Innovation) disponible dans l'environnement *Database Preview*. Côté MySQL, un projet tiers (WarpSQL, « coldfront ») charge des tables MySQL dans un column store DuckDB en mémoire pour l'analytique.
- **Oracle AI Database 26ai** : édition **Standard Edition 2** officiellement disponible à partir de la RU 23.26.4.0.0 (octobre 2026). Les clients SE2 peuvent enfin quitter 19c pour la nouvelle ligne.
- **MongoDB / SQL Server** : pas d'annonce technique notable cette semaine (dernière stable MongoDB repérée : 8.3.8, août).

## À retenir pour un DBA

1. **Avant de passer en PG 19**, auditer la config : ressortir les plans des requêtes analytiques avec et sans JIT, recalculer les paramètres de verrous, mettre à jour la supervision (`pg_stat_subscription_stats`) et vérifier qu'aucun client n'utilise RADIUS.
2. **Planifier le remplacement de `pg_repack`** par `REPACK (CONCURRENTLY)`, et garder `pg_plan_advice`/`pg_stash_advice` comme filet de sécurité contre les régressions de plan après migration.
3. **Valkey 9.2** : les snapshots sans fork et la compression de réplication répondent à deux problèmes classiques en production (mémoire pendant les sauvegardes, bande passante entre zones). Tester en préproduction, surtout avec de gros sorted sets.
4. **DuckDB** : si vous attendiez une version corrective, la 2.0.1 est là. Migration du stockage obligatoire.

*Limite : sources consultées via moteur de recherche uniquement (accès direct aux sites bloqué dans cet environnement). Les éléments marqués ⚠️ ou « source secondaire » restent à vérifier dans les notes officielles.*

Sources : [PG 19 — annonce](https://www.postgresql.org/about/news/postgresql-19-released-3449/) · [PG 19 — press kit](https://www.postgresql.org/about/press/presskit19/) · [PG 19 — notes de version](https://www.postgresql.org/docs/19/release-19.html) · [EDB — PG 19](https://enterprisedb.com/blog/postgresql-19-what-changed-what-matters-and-what-test-now) · [Bytebase — PG 19](https://bytebase.com/blog/postgres-19-features-im-excited-about) · [Neon — PG 19](https://neon.com/blog/postgres-19-is-out-try-it-on-neon) · [LinuxCompatible — PG 19 upgrade](https://www.linuxcompatible.org/story/postgresql-19-released-key-features-changes-and-upgrade-guide/) · [PG 18 — annonce](https://www.postgresql.org/about/news/postgresql-18-released-3142/) · [Neon — AIO PG 18](https://neon.com/postgresql/18/asynchronous-io) · [Valkey releases](https://github.com/valkey-io/valkey/releases) · [valkey.io](https://valkey.io/) · [Linuxiac — Cloud.gov/Valkey](https://linuxiac.com/us-governments-cloud-gov-drops-redis-in-favor-of-valkey/) · [DuckDB 2.0.0](https://duckdb.org/2026/10/21/announcing-duckdb-200) · [DuckDB (Wikipedia)](https://en.wikipedia.org/wiki/DuckDB) · [ClickHouse — newsletter nov. 2026](https://clickhouse.com/blog/202611-newsletter) · [ClickHouse (endoflife.date)](https://endoflife.date/clickhouse) · [VillageSQL 13 nov.](https://villagesql.com/blog/village-news-mysql-news-events-13-november-2026/) · [VillageSQL 18 nov.](https://villagesql.com/blog/village-news-mysql-news-events-18-november-2026/) · [Oracle 26ai SE2](https://mikedietrichde.com/2026/11/10/oracle-ai-database-26ai-standard-edition-se2-is-available/)

---

# Actualité technique des bases de données — 2026-11-16

## PostgreSQL 19 : GA attendue ce jeudi 19 novembre

- **Calendrier** : RC 1 publiée le 15 oct. ; RC 2 était prévue le 12 nov. (publication non confirmée par mes sources) ; **GA prévue le jeudi 19 nov. 2026**. Un brouillon du communiqué de sortie daté du 19 nov. circule déjà sur les listes postgresql.org.
- **Optimisation / maintenance** — ce qui change vraiment le quotidien :
  - `REPACK [CONCURRENTLY]` : remplace `VACUUM FULL` et `CLUSTER`, en ligne avec `CONCURRENTLY` (fin de la dépendance à `pg_repack` pour beaucoup).
  - **Autovacuum parallèle** sur les index : plafond global `autovacuum_max_parallel_workers`, surcharge par table `autovacuum_parallel_workers`. **Désactivé par défaut (0)** : il faut l'activer explicitement.
  - **Priorisation de l'autovacuum par score**, exposée dans la nouvelle vue `pg_stat_autovacuum_scores` : on voit enfin *pourquoi* une table passe avant une autre.
  - Vérifications de clés étrangères plus rapides et améliorations du planificateur.
- ⚠️ **SQL/PGQ** (`CREATE PROPERTY GRAPH`, `GRAPH_TABLE`) : confirmé **retiré** de la 19 ; des articles grand public le présentent encore comme inclus.

## DuckDB 2.0.0 LTS « Cinnamon Teal » — sortie confirmée (21 oct.)

Corrige l'incertitude des rapports précédents : la 2.0 est sortie, en **LTS** (support jusqu'à oct. 2027 au moins).

- **Mode client/serveur** via le protocole *Quack* (passé en stable) : `quack_serve` côté serveur, `CONNECT` / `DISCONNECT` en SQL côté client. DuckDB sort de l'embarqué pur.
- **I/O asynchrone** (Parquet/CSV), nouveau **parseur SQL basé sur PEG**, **triggers**, type **`VARIANT`** de première classe, mode « agent » du CLI.
- ⚠️ **Format de stockage modifié (rupture)** : prévoir une migration des fichiers `.duckdb` existants.

## ClickHouse 26.10 (6 nov.)

- 104 nouvelles fonctionnalités, **225 optimisations de performance**, 739 correctifs.
- Côté perf : `GROUP BY` plus rapide, **débordement sur disque pour les sous-requêtes `IN`** (fin de certains OOM), cache de colonnes expérimental.
- Côté SQL : composition de fonctions, conditions de `JOIN` plus souples, lecture de fichiers SQLite.

## Autres moteurs

- **MariaDB** (3 nov.) : nouvelle plateforme Enterprise réunissant Enterprise Server 12.3, MariaDB Exa (analytique) et GridGain (in-memory) — transactionnel + analytique + vectoriel sous une seule offre, positionnée « agents IA » ; certification **FIPS 140-3**. Maintenance Q3 publiée pour 12.3 / 11.8 / 11.4 / 10.11.
- **MySQL** : rien de neuf depuis les versions d'octobre (26.10 Innovation, LTS 9.7.x / 8.4.x). Rappel : passage au versionnement calendaire (AA.MM) et MySQL 8.0 en *Sustaining Support* depuis avril.
- **Valkey** : 9.1.3 (26 oct.) ; la branche 9.1 apporte rechargement automatique des certificats TLS, **ACL au niveau base** (multi-tenant dans une instance) et Valkey Admin en GA.
- **Aurora DSQL** (rappel, rel. notes d'août) : support des **clés étrangères** et des **index sur expressions**, plus Database Insights par requête — deux manques majeurs du lancement comblés.
- **Redis / MongoDB / SQL Server / Oracle** : aucune annonce technique notable repérée cette semaine.

## À retenir pour un DBA

1. **PG 19** : préparer la montée de version dès la GA ; dans `postgresql.conf`, activer et calibrer `autovacuum_max_parallel_workers` sur les grosses tables à forte rotation, et surveiller `pg_stat_autovacuum_scores`.
2. **DuckDB 2.0** : ne pas mettre à jour sans plan de migration du stockage ; le mode serveur rend DuckDB envisageable comme petit moteur analytique partagé.
3. **ClickHouse 26.10** : les sous-requêtes `IN` volumineuses peuvent désormais déborder sur disque — revoir les limites mémoire qui servaient de garde-fou.

*Limite : recherche web partielle ; plusieurs sources sont secondaires, éléments ⚠️ à vérifier dans les notes officielles.*

Sources : [PG 19 RC 1](https://www.postgresql.org/about/news/postgresql-19-rc-1-3409/) · [PG 19 notes de version](https://www.postgresql.org/docs/19/release-19.html) · [PG 19 Beta 2](https://postgresql.org/about/news/postgresql-19-beta-2-released-3350) · [EDB — PG 19](https://enterprisedb.com/blog/postgresql-19-what-changed-what-matters-and-what-test-now) · [DuckDB 2.0.0](https://duckdb.org/2026/10/21/announcing-duckdb-200) · [ClickHouse 26.10](https://clickhouse.com/blog/clickhouse-release-26-10) · [MariaDB Enterprise Platform](https://mariadb.com/resources/blog/announcing-the-release-of-mariadb-enterprise-platform-2026/) · [Blocks & Files — MariaDB](https://www.blocksandfiles.com/ai-ml/2026/11/04/mariadb-upscales-into-single-database-for-enterprise-ai-agents/5307312) · [MySQL juillet 2026](https://blogs.oracle.com/mysql-jp/mysql-july-2026-ga-releases-now-available-jp) · [Valkey](https://en.wikipedia.org/wiki/Valkey) · [Aurora DSQL release notes](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/release-notes.md)

---

# Actualité technique des bases de données — 2026-11-09

## PostgreSQL 19 : RC 2 jeudi, GA prévue le 19 nov.

- **Calendrier** : RC 1 publiée ; RC 2 prévue le **12 nov. 2026**, GA le **19 nov. 2026** sauf bug bloquant. La GA a glissé par rapport à l'objectif initial (fin octobre) à cause du volume de rapports de bugs en bêta (source secondaire).
- **Fonctionnalités à retenir** :
  - `REPACK [CONCURRENTLY]` : remplaçant en ligne de `VACUUM FULL`/`CLUSTER`.
  - Autovacuum parallèle (`autovacuum_max_parallel_workers`).
  - `WAIT FOR LSN` : lecture de ses propres écritures sur les réplicas.
  - Réplication logique des séquences (utile pour les montées de version en ligne).
  - SQL : `GROUP BY ALL`, `ON CONFLICT DO SELECT`.
  - Sécurité : support serveur de SNI.
  - `pg_plan_advice` : contrôle des décisions du planificateur.
- ⚠️ **SQL/PGQ** : déjà signalé comme retiré en Beta 4 ; certaines sources le décrivent encore dans la 19. Se fier aux notes de version officielles.

## Autres moteurs (sources secondaires, à vérifier)

- **MySQL** : versions d'octobre 2026 annoncées par Oracle : 26.10 (Innovation), plus 9.7.4 et 8.4.13 (LTS). Corrige l'info « 9.7.1 » du rapport précédent.
- **MariaDB** : 13 annoncée stable en septembre, avec un moteur de stockage intégrant DuckDB pour l'analytique ; 11.4.13 (maintenance) le 24 août.
- **DuckDB** : v2.0 en alpha en septembre, publication finale non confirmée ; le CLI v2.0 aurait un « mode agent » réduisant les tokens lus par les agents LLM.
- **SQLite** : correctif mineur sur les CTE récursives ; une étude suggère SQLite + extensions pour la recherche hybride (lexicale + sémantique) sans base vectorielle dédiée.

## À retenir pour un DBA

1. Tester PG 19 sur RC 2 ; prévoir `REPACK` à la place de `pg_repack`/`VACUUM FULL`.
2. Évaluer l'autovacuum parallèle sur les grosses tables à forte rotation.
3. MariaDB + DuckDB : à surveiller pour de l'analytique sans ETL.

*Limite : recherche web partielle ; éléments ⚠️ à confirmer.*

Sources : [PG 19 RC 1](https://www.postgresql.org/about/news/postgresql-19-rc-1-released-3409/) · [PG 19 Beta 1](https://www.postgresql.org/about/news/postgresql-19-beta-1-released-3313/) · [Neon PG19](https://neon.com/postgresql/postgresql-19-new-features) · [MySQL octobre 2026](https://blogs.oracle.com/mysql/?p=5419) · [MariaDB 13](https://alternativeto.net/news/2026/9/mariadb-13-stable-brings-improved-sql-compatibility-innodb-features-and-duckdb-integration/) · [DuckDB newsletter sept.](https://motherduck.com/blog/duckdb-ecosystem-newsletter-september-2026/)

---

# Actualité technique des bases de données — 2026-11-02

## PostgreSQL 19 : sur la dernière ligne droite

- **Calendrier** : RC 1 publiée ; RC 2 prévue le 12 nov. 2026, disponibilité générale (GA) prévue le **19 nov. 2026** sauf bug bloquant. Les correctifs de la grosse mise à jour mineure du 12 nov. ont été intégrés en amont dans la 19.
- **Beta 1 (4 juin 2026)** : poursuite du sous-système d'I/O asynchrone introduit en PG 18 ; activation de la réplication logique sans redémarrage du serveur.
- **Beta 4 (24 sept. 2026)** : le support SQL/PGQ (requêtes sur graphes de propriétés) a été retiré de la 19 pour laisser plus de temps à la relecture, avec d'autres fonctionnalités reportées.
- Notes de version : <https://www.postgresql.org/docs/19/release-19.html>

## Autres pistes (à confirmer, sources secondaires)

- **DuckDB** : v1.5.6 (correctif) ; une v2.0.0 serait annoncée pour octobre — non vérifié sur le site officiel.
- **MySQL** : dernière version mentionnée 9.7.1 (juin 2026) ; le type natif `VECTOR` reste moins mature que `pgvector`.
- **Oracle** : Oracle Database 26ai (recherche vectorielle intégrée) disponible sur Amazon RDS depuis le 7 juil. 2026.
- **pgvector** : aucune nouvelle version repérée.

## À retenir pour un DBA

1. Planifier des tests de montée de version vers PG 19 dès la RC (I/O asynchrone : surveiller les profils de latence).
2. Ne pas compter sur SQL/PGQ en 19.
3. La recherche vectorielle se banalise dans les moteurs généralistes (Oracle 26ai, MySQL, pgvector).

*Limite : recherche web restreinte, résultats partiels ; les dates marquées « à confirmer » doivent être vérifiées.*

Sources : [PG 19 Beta 1](https://www.postgresql.org/about/news/postgresql-19-beta-1-released-3313/) · [PG 19 Beta 4](https://www.postgresql.org/about/news/postgresql-19-beta-4-3386/) · [PG 19 RC 1](https://www.postgresql.org/about/news/postgresql-19-rc-1-released-3409/)

---

# Actualité technique des bases de données — 2026-10-26

> Sources : recherches web du 2026-10-26 (notes de version PostgreSQL, Percona, Alibaba Cloud, presse spécialisée). Les éléments marqués ⚠️ proviennent de sources secondaires et sont à vérifier dans les notes de version officielles.

## PostgreSQL 19 (Beta 3, mise à jour du 13 août 2026)

- **Insertions** : jusqu'à 2x plus rapides lorsque des contraintes de clé étrangère sont présentes.
- **Planificateur / exécuteur** : nouvelles optimisations d'anti-join, usage élargi des tris incrémentaux, *eager aggregation*, lectures de stockage plus rapides en parallel seq scan.
- **I/O asynchrones** : `io_method=worker` ajuste désormais automatiquement le nombre de workers (bornes min/max configurables).
- **`pg_plan_advice`** : nouvelle extension pour stabiliser et contrôler les décisions du planificateur.
- **`REPACK`** : nouvelle commande (réorganisation de tables, successeur naturel de `VACUUM FULL`/`CLUSTER`/`pg_repack`).
- **SQL/PGQ** : requêtes de graphes de propriétés dans le SQL standard.
- **JIT désactivé par défaut**.
- **Maintenance** : releases 18.6, 17.11, 16.15, 15.19, 14.24 corrigeant 28 vulnérabilités. **PostgreSQL 14 atteint sa fin de vie le 12 novembre 2026** : planifier la migration.

## MySQL / Percona

- ⚠️ MySQL en est à la série 9.7 ; Percona discute (août 2026) d'une option de moteur de stockage DuckDB pour MySQL, signe de la convergence OLTP/analytique.

## MongoDB

- ⚠️ MongoDB 8.3 (mai 2026 chez Alibaba Cloud) : agrégation étendue, gestion du sharding retravaillée, journal des requêtes lentes en direct, suivi mémoire par requête. Percona propose un Technical Preview de son build 8.3 (juillet 2026), non destiné à la production.

## Redis

- Redis 8 intègre Search, JSON, TimeSeries et filtres de Bloom dans le cœur de la distribution.
- ⚠️ Pré-versions 8.8 : limitation de débit native GCRA et nouveautés Streams.

## Tendances à retenir

1. Le planificateur devient pilotable et observable (`pg_plan_advice`, AQE) : moins de régressions de plan en production.
2. L'I/O asynchrone se généralise et se règle automatiquement.
3. Convergence OLTP/OLAP : DuckDB s'invite dans l'écosystème MySQL et PostgreSQL.
4. Les modules (recherche, JSON, séries temporelles) migrent dans le cœur des moteurs NoSQL.
5. Action immédiate : migrer hors de PostgreSQL 14 avant le 12 novembre.

---

# 2026-10-19 — Actualité technique des bases de données

> Sources secondaires (blogs, agrégateurs) : à recouper avec les release notes officielles avant toute décision. Les points incertains sont signalés.

## PostgreSQL 19 — RC1 publiée, GA décalée en novembre
- **RC1** disponible ; **RC2 prévue le 12 novembre** (avec la release de maintenance des versions supportées) et **GA le 19 novembre 2026** (sauf blocage). Le calendrier a glissé : la bêta 4 (24 sept.) annonçait une GA en octobre.
- Fonctions phares inchangées : `REPACK … CONCURRENTLY`, autovacuum parallèle sur les index, synchronisation des séquences en réplication logique, `pg_plan_advice`, `WAIT FOR LSN`.
- ⚠️ Points d'attention à l'upgrade (source secondaire) : **JIT désactivé par défaut**, **suppression du support RADIUS**. Migration via `pg_upgrade` ou dump/restore.
- **Échéance** : PostgreSQL 14 en fin de support le **12 novembre 2026**.

## Analytique / embarqué
- **ClickHouse** : 26.9 en stable (patch 26.9.18.11, 13 oct.), patchs simultanés sur les LTS 26.8 et 26.3. Axes de la 26.8 : SQL « pipeliné », nouveaux tokenizers de texte, requêtes en arrière-plan.
- **DuckDB** : 2.0 toujours à venir (preview août : extension *Quack* pour interroger d'autres bases, I/O asynchrone, positionnement « DuckDB en mode serveur »). **Fins de support** : 1.5 le 1ᵉʳ novembre, 1.4 LTS le 17 novembre (dates issues d'un site tiers, à confirmer).

## Cache / NoSQL
- **Valkey 9.1** : jusqu'à ~10 % de mémoire en moins, ACL au niveau base, commande `CLUSTERSCAN`.

## MySQL
- Pas de nouveauté majeure repérée cette semaine ; rappel : Oracle AI World du 25 au 28 octobre (annonces probables). VillageSQL (fork MySQL à extensions, alpha, 35 M$ levés) reste à suivre.

## À retenir
1. Caler les tests PG 19 sur RC1/RC2 (JIT off, RADIUS, REPACK) ; GA le 19 nov.
2. Migration hors PG 14 avant le 12 novembre.
3. Vérifier la version DuckDB utilisée avant les EOL de novembre.

*Sources : [PostgreSQL 19 RC1](https://www.postgresql.org/about/news/postgresql-19-rc-1-released-3409/), [PostgreSQL 19 RC1 – warp2search](https://www.warp2search.net/story/postgresql-19-rc1-released-native-repack-parallel-autovacuum-and-upgrades-to-watch/), [PostgreSQL 19 beta 4](https://www.postgresql.org/about/news/postgresql-19-beta-4-3386/), [ClickHouse versions](https://versionlog.com/clickhouse/), [DuckDB EOL](https://endoflife.ai/article-duckdb-eol), [DuckDB Ecosystem Newsletter juillet 2026](https://motherduck.com/blog/duckdb-ecosystem-newsletter-july-2026/), [VillageSQL – InfoQ](https://www.infoq.com/news/2026/02/villagesql-mysql).*

---

# 2026-10-12 — Actualité technique des bases de données


> Sources secondaires (blogs, agrégateurs) : à recouper avec les release notes officielles avant toute décision. Les points incertains sont signalés.

## PostgreSQL 19 — en fin de bêta
- Bêta 1 le 4 juin 2026, bêta 3 le 13 août (avec les correctifs de sécurité 18.6 / 17.11 / 16.15 / 15.19 / 14.24, 28 CVE). Une bêta 4 aurait suivi ; release candidate puis GA attendus en octobre.
- **REPACK** (avec `CONCURRENTLY`) : remplace `VACUUM FULL` / `CLUSTER` sans bloquer lectures/écritures.
- **Autovacuum parallèle** du nettoyage d'index (`autovacuum_max_parallel_workers`) et priorisation des tables par score.
- **Réplication logique** : synchronisation des séquences ; activation sans redémarrage avec `wal_level = replica`.
- **`pg_plan_advice`** : figer des décisions du planificateur (stabilité des plans après upgrade).
- **`WAIT FOR LSN`** : cohérence « read-your-writes » sur les réplicas.
- Nouveaux défauts (à vérifier) : JIT désactivé, compression TOAST en lz4.
- ⚠️ Selon la couverture de la bêta 4, SQL/PGQ, bascule en ligne des checksums et merge/split de partitions auraient été retirés ; les sources divergent.
- **Échéance** : PostgreSQL 14 en fin de support le **12 novembre 2026**.

## MySQL / Oracle
- Nouveau versionnement calendaire : **MySQL 26.7.0** (Innovation) en parallèle de la LTS **9.7.x** (9.7.2).
- **Thread pool** disponible pour la première fois dans Community Server (26.7.0 / 9.7.2).
- Préversion **MySQL 26.10.0** (MySQL Labs, hors production) : **MySQL REST Service** intégré au serveur, sans MySQL Router.
- Oracle ajoute des **patchs de sécurité critiques mensuels** en plus du cycle trimestriel (CPU).
- Recherche vectorielle : plugin MyVector compatible 26.7, et arrivée dans Percona Server for MySQL.
- Oracle AI World : 25-28 octobre (Las Vegas) ; Oracle Database SE2 annoncée pour octobre.

## Analytique / embarqué
- **DuckDB 2.0 (alpha)** : lectures Parquet sur S3 2 à 3× plus rapides (pool de téléchargement I/O asynchrone) ; régression connue sur les casts de listes `VARIANT` (plus lents que JSON).
- **Databricks SQL** : *query tags* (étiquettes clé/valeur pour attribution des coûts) en GA depuis le 30 septembre.

## Marché
- **Supabase** lève 150 M$ (2 octobre) et rachète **Turso** (réécriture de SQLite en Rust) pour des bases orientées agents IA. Consolidation Postgres + SQLite/edge à suivre.

## À retenir
1. Planifier la migration hors PostgreSQL 14 avant le 12 novembre.
2. Tester PG 19 RC (JIT off, TOAST lz4, REPACK) en préproduction.
3. Surveiller la stabilisation du versionnement MySQL 26.x vs 9.7 LTS.

*Sources : [postgresql.org](https://www.postgresql.org/about/news/postgresql-19-beta-1-released-3313/), [Snowflake – Postgres 19](https://www.snowflake.com/en/blog/engineering/postgresql-19-features-beta/), [Neon – PG 19](https://neon.com/postgresql/postgresql-19-new-features), [Village News MySQL 6 oct. 2026](https://villagesql.com/blog/village-news-mysql-news-events-6-october-2026/), [Oracle DB Monthly News sept. 2026](https://blogs.oracle.com/coretec/oracle-database-monthly-news-september-2026-quick-links), [Azure Databricks sept. 2026](https://learn.microsoft.com/en-us/azure/databricks/release-notes/product/2026/september).*

---

# 2026-10-05 — Actualité technique des bases de données

## PostgreSQL 19 (Beta 4 le 24 sept., RC début octobre, GA d'ici fin octobre)
Beta 1 le 4 juin, Beta 2 le 16 juillet 2026. Points marquants :
- `REPACK ... CONCURRENTLY` : reconstruction de tables en ligne, sans verrou bloquant.
- I/O asynchrone : pool de workers auto-dimensionné (`io_min_workers` / `io_max_workers`).
- Autovacuum parallèle.
- Extension `pg_plan_advice` : épinglage de plans de requêtes.
- Requêtes de graphes natives SQL/PGQ (property graphs).
- Insertions jusqu'à 2x plus rapides avec contraintes de clés étrangères.
- Changements de défauts : JIT désactivé, compression TOAST en `lz4`.

À tester avant migration : les changements de défauts (JIT, TOAST) peuvent modifier les profils de performance.

## DuckDB / écosystème analytique
- DuckDB 2.0 annoncée ; DuckLabs rejoint AWS (DuckDB, DuckLake, Quack restent MIT, gérés par la DuckDB Foundation).
- MotherDuck rachète Tower.dev (agents IA pour l'ingénierie de données).
- Extension MSSQL : protocole TDS natif, filter pushdown, transactions, bulk load vers SQL Server.

## MySQL / forks
- AliSQL (Alibaba) intègre DuckDB comme moteur OLAP colonnaire et la recherche vectorielle HNSW (`VECTOR(N)` jusqu'à 16 383 dimensions, `COSINE_DISTANCE`).

## Tendance
Convergence OLTP/OLAP (DuckDB embarqué dans les moteurs OLTP), vectoriel natif partout, et automatisation de la maintenance (vacuum, repack, plans).

Sources : [PostgreSQL 19 Beta 1](https://www.postgresql.org/about/news/postgresql-19-beta-1-released-3313/), [DEV – PG19 changes](https://dev.to/mr_manushukla/postgresql-19-5-production-changes-to-test-before-the-september-2026-ga-5ged), [MotherDuck – DuckDB newsletter sept. 2026](https://motherduck.com/blog/duckdb-ecosystem-newsletter-september-2026/)

---

# Actualité technique des bases de données — 2026-09-28

---

## 1. PostgreSQL 19 : Beta 4 publiée, cap sur la RC début octobre

**PostgreSQL 19 Beta 4** est sortie le 24 septembre 2026. Le calendrier se confirme : après une bêta particulièrement longue, l'équipe de release management vise désormais une **release candidate début octobre**, puis une disponibilité générale « d'ici fin octobre ».

**Nouveautés majeures confirmées pour la GA :**
- **`REPACK`** : nouvelle commande qui fusionne les usages de `VACUUM FULL` et `CLUSTER` pour récupérer l'espace disque et réorganiser une table, avec une option `CONCURRENTLY` permettant de repacker sans bloquer les lectures/écritures.
- **Réplication logique des séquences** : les valeurs de séquences sont désormais répliquées logiquement, comblant un manque historique.
- **Autovacuum parallélisé** avec un nouveau système de scoring qui priorise les tables ayant le plus besoin d'un VACUUM/ANALYZE.

**Fonctionnalités définitivement retirées du cycle bêta :** les Property Graph Queries (SQL/PGQ), le changement de checksum en ligne (« online checksum switching »), `FOR PORTION OF` et les commandes `MERGE/SPLIT PARTITION` — reportées à PostgreSQL 20.

Sources : [PostgreSQL 19 Beta 4 Released](https://www.postgresql.org/about/news/postgresql-19-beta-4-released-3386/), [PostgreSQL 19 GA target moves to October, SQL/PGQ graph queries pulled (faun.dev)](https://faun.dev/news/postgresql-19-ga-slips-to-october-sqlpgq-graph-queries-reverted/), [PostgreSQL 19 release date: what is actually scheduled (Layerbase)](https://layerbase.com/blog/when-will-postgres-19-be-released)

---

## 2. ClickHouse Open House 2026 : réplication Postgres en temps réel, SQL en pipeline

ClickHouse a ouvert **Open House 2026**, sa conférence utilisateurs annuelle, avec l'un de ses trimestres les plus denses en annonces depuis sa création.

**ClickHouse 26.8 (LTS)** introduit :
- Des **background queries** et un nouvel opérateur **`|>`** pour écrire du SQL sous forme de pipeline (à la manière de PRQL).
- De nouveaux **tokenizers de texte** pour le japonais et le chinois dans l'indexation full-text.
- Des intégrations data lake étendues, et des requêtes Parquet/agrégation/jointure plus rapides.

**WalShadow**, un moteur open source qui réplique les données PostgreSQL vers ClickHouse directement depuis le WAL physique (réplication sub-seconde), est disponible en open source ou en preview privée sur ClickHouse Managed Postgres. **On-Demand Compute** (scaling de requêtes individuelles sur des workers dédiés à la demande) progresse également, avec des previews d'AI functions et de support PromQL.

Source : [ClickHouse — September 2026 newsletter](https://clickhouse.com/blog/202609-newsletter)

---

## 3. Vecteurs : le type de données se banalise, MySQL rejoint le mouvement

La tendance amorcée ces derniers mois se confirme : le vecteur devient un **type de donnée standard** plutôt qu'une catégorie de base à part entière, et un mouvement de retour vers l'infrastructure relationnelle traditionnelle s'observe face aux bases 100 % vectorielles.

- **Percona Server for MySQL 9.7.2-2** ajoute une fonction **`DISTANCE()`** (métriques COSINE, EUCLIDEAN, MANHATTAN, DOT) permettant de classer des embeddings directement en SQL — mais sans indexation ANN native (HNSW) pour l'instant, qui nécessite encore des extensions.
- **Oracle** (23ai), **PostgreSQL** (`pgvector`/`pgvectorscale`) et **MongoDB Atlas Vector Search** poursuivent l'intégration native du vecteur dans leur moteur généraliste.
- Signal de marché : **MySQL Galera Cluster atteint sa fin de vie le 30 septembre 2026**, tandis que **MySQL Workbench 26.7**, entièrement reconstruit sur les fondations de MySQL Shell, remplace l'ancien Workbench 8 (C++, désormais EOL) — un changement d'architecture plutôt qu'une simple mise à jour.

Sources : [Percona — Building the Future of MySQL: Vector Support and Binlog Server](https://www.percona.com/blog/building-the-future-of-mysql-announcing-plans-for-mysql-vector-support-and-a-mysql-binlog-server/), [Village News: MySQL News + Events, 21 September 2026](https://villagesql.com/blog/village-news-mysql-news-events-21-september-2026/), [Top 9 Vector Databases as of September 2026 (Shakudo)](https://www.shakudo.io/blog/top-9-vector-databases)

---

## 4. IA ↔ bases de données : Oracle généralise MCP, Databricks et Snowflake accélèrent sur l'IA embarquée

**Oracle** a mis en disponibilité générale l'intégration du **Model Context Protocol (MCP)** dans Oracle Database, ouvrant l'accès IA-natif à la base sur toute plateforme supportant MCP. Les développeurs peuvent s'y connecter via Oracle SQL Developer (avec Copilot pour VS Code) ou via le CLI SQLcl, pour interroger des données, générer des rapports ou exécuter des requêtes vectorielles. L'accès en langage naturel est désormais aussi directement intégré à la console Oracle Database et à l'OCI Enterprise AI SQL Assistant.

Côté entrepôts de données :
- **Snowflake** a mis en disponibilité générale l'**évolution de partitions** pour les tables Iceberg gérées par Snowflake (ajout/suppression/remplacement de clés de partition sans réécrire les données), et introduit **Cortex AI Function Evaluation** (preview publique) ainsi que **Cortex AI Function Optimization** pour des opérations IA plus efficaces.
- **Databricks** a ajouté la recherche web publique à **Genie One**, généralisé le **Genie One MCP server**, et rendu OpenSharing disponible pour partager des metric views entre metastores et comptes.

Sources : [Oracle Database MCP integration opens up AI-driven database access (SDxCentral)](https://www.sdxcentral.com/news/oracle-database-mcp-integration-opens-up-ai-driven-database-access/), [Announcing the Oracle Autonomous AI Database MCP Server](https://blogs.oracle.com/machinelearning+selectai/announcing-the-oracle-autonomous-ai-database-mcp-server), [Databricks Release Notes — September 2026 (Releasebot)](https://releasebot.io/updates/databricks), [Snowflake — All release notes](https://docs.snowflake.com/en/release-notes/all-release-notes)

---

## 5. Microsoft SQL : Database Hub et cadence de correctifs

Microsoft pousse son offensive « gouvernance unifiée » avec **Database Hub**, qui centralise exploration, observabilité, gouvernance et optimisation sur l'ensemble de l'estate SQL (SQL Server, Azure SQL, SQL database in Fabric) sans changer la manière dont chaque service est déployé — un thème central de la Microsoft Fabric and SQL Community Conference 2026 (Barcelone, 28 septembre – 1er octobre).

Côté maintenance : **SQL Server 2022 Cumulative Update 27** livre 41 correctifs, dont un fix pour une fuite mémoire touchant l'exécution parallèle des requêtes `SHORTEST_PATH` dans les bases de graphes (croissance persistante d'`OBJECTSTORE_SOSTASK`). **SSMS 22.6.0** ajoute la création de projet depuis une base dans l'Object Explorer et l'authentification Entra pour Storage Browser et l'import/export DACPAC.

Sources : [What's next for SQL performance, scale, AI, and developer productivity (Microsoft SQL Server Blog)](https://www.microsoft.com/en-us/sql-server/blog/2026/08/13/whats-next-for-sql-performance-scale-ai-and-developer-productivity-at-the-european-sql-community-conference/), [SQL Server 2022 Updates — September 2026 (Releasebot)](https://releasebot.io/updates/microsoft/sql-server-2022), [What's new across Microsoft SQL in 2026 so far (Azure SQL Dev Corner)](https://devblogs.microsoft.com/azure-sql/whats-new-across-microsoft-sql-in-2026-so-far-sql-server-azure-sql-and-sql-database-in-fabric/)

---

## Synthèse

| Axe | Signal fort de la semaine |
|---|---|
| Cœur relationnel | PostgreSQL 19 Beta 4 publiée (24/09) ; RC visée début octobre ; `REPACK`, autovacuum parallélisé confirmés |
| Analytique | ClickHouse 26.8 LTS (pipeline SQL `\|>`, WalShadow pour réplication Postgres temps réel) ; Open House 2026 |
| Vecteurs | Le vecteur devient un type de donnée standard ; MySQL/Percona ajoute `DISTANCE()` ; fin de vie de MySQL Galera Cluster |
| IA ↔ données | Oracle généralise MCP en GA ; Snowflake (Cortex AI Function Optimization) et Databricks (Genie One MCP) accélèrent |
| Écosystème Microsoft | Database Hub unifie gouvernance/optimisation multi-service ; SQL Server 2022 CU27, SSMS 22.6.0 |

> Cette semaine confirme deux mouvements de fond : l'intégration IA quitte le stade expérimental pour devenir un standard managé (MCP généralisé chez Oracle, Snowflake, Databricks), tandis que les moteurs analytiques (ClickHouse, PostgreSQL) rivalisent désormais sur la réplication temps réel et la réduction de la friction opérationnelle plutôt que sur des features isolées.

---

*Rapport rédigé le 2026-09-28 — Sources principales : documentation et blogs officiels PostgreSQL, ClickHouse, Oracle, Microsoft, Snowflake, Databricks ; presse technique (SDxCentral, Releasebot, Layerbase, faun.dev, Shakudo, Village News/daily.dev).*
