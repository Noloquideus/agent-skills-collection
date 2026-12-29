# Databases and storage technologies

## Relational databases — SQL

For backend apps, online stores, CRM, ERP, and financial systems.

| Name | Use for | License |
| --- | --- | --- |
| PostgreSQL | Universal object-relational DBMS | Free |
| MySQL | Web apps and transactional systems | Freemium |
| MariaDB | MySQL alternative | Free |
| SQLite | Local embedded DB without a separate server | Free |
| Microsoft SQL Server | Enterprise apps and business intelligence | Freemium |
| Oracle Database | Large enterprise and banking systems | Freemium |
| IBM Db2 | Enterprise data processing | Freemium |
| Firebird | Compact relational DBMS | Free |
| H2 Database | Embedded Java database for apps and testing | Free |
| Apache Derby | Embedded SQL database on Java | Free |
| SAP HANA | Enterprise in-memory DBMS | Freemium |
| InterSystems IRIS | Enterprise and medical information systems | Freemium |

## Document databases — NoSQL

For JSON-like documents, product catalogs, content, and data with a changing structure.

| Name | Use for | License |
| --- | --- | --- |
| MongoDB | Universal document DB | Freemium |
| Apache CouchDB | JSON documents, replication, and sync | Free |
| Couchbase | Distributed document DB and caching | Freemium |
| RavenDB | Document DB with ACID transactions | Freemium |
| FerretDB | MongoDB-compatible interface on top of PostgreSQL | Free |
| Firestore | Cloud document DB for mobile and web apps | Freemium |
| Amazon DocumentDB | Managed MongoDB-compatible DB | Paid |
| Azure Cosmos DB | Globally distributed multi-model DB | Freemium |
| RethinkDB | Document DB with change subscriptions | Free |

## Key-value and in-memory databases

For caching, user sessions, counters, fast operations, and temporary data.

| Name | Use for | License |
| --- | --- | --- |
| Redis | Caching, sessions, data structures, and queues | Freemium |
| Valkey | Open Redis-compatible alternative | Free |
| Dragonfly | High-performance Redis-compatible store | Freemium |
| KeyDB | Multithreaded Redis-compatible DB | Free |
| Memcached | Distributed in-memory caching | Free |
| Garnet | Fast cache server from Microsoft | Free |
| Aerospike | High-load systems with low latency | Freemium |
| Hazelcast | Distributed in-memory storage and processing | Freemium |
| Apache Ignite | Distributed DB and in-memory compute | Free |
| Amazon DynamoDB | Managed key-value and document DB | Freemium |
| FoundationDB | Distributed transactional key-value store | Free |
| etcd | Distributed config and Kubernetes state | Free |
| TiKV | Distributed transactional key-value store | Free |
| Tarantool | High-speed storage and Lua execution | Freemium |

## Analytical databases — OLAP

For analytics, dashboards, logs, reports, and large data volumes.

| Name | Use for | License |
| --- | --- | --- |
| ClickHouse | High-speed columnar analytical DBMS | Freemium |
| DuckDB | Embedded analytical DB for SQL, CSV, and Parquet | Free |
| Apache Druid | Real-time event analytics | Free |
| Apache Pinot | Low-latency analytics of large data streams | Free |
| Apache Doris | Distributed SQL analytics | Free |
| StarRocks | High-performance analytics and complex SQL | Free |
| MonetDB | Columnar analytical DBMS | Free |
| Snowflake | Cloud analytical data warehouse | Paid |
| Google BigQuery | Serverless big data analytics | Freemium |
| Amazon Redshift | AWS cloud analytical warehouse | Paid |
| Databricks | Lakehouse platform for analytics and ML | Freemium |
| Vertica | Enterprise columnar analytical DBMS | Paid |
| Teradata | Enterprise big data analytics | Paid |
| Tinybird | Analytical APIs over streaming data | Freemium |
| MotherDuck | Cloud analytical platform based on DuckDB | Freemium |

## Vector databases

For AI agents, RAG, embeddings, semantic search, recommendations, and long-term memory.

| Name | Use for | License |
| --- | --- | --- |
| Qdrant | Vector search with metadata filtering | Freemium |
| Milvus | Scalable vector DB | Free |
| Weaviate | Vector and hybrid search | Freemium |
| Pinecone | Managed cloud vector DB | Freemium |
| Chroma | Embedding store for LLM apps | Freemium |
| pgvector | PostgreSQL extension for vector search | Free |
| LanceDB | Multimodal vector storage and search | Freemium |
| Vespa | Search systems and recommendation services | Freemium |
| Marqo | Multimodal semantic search | Free |
| Vald | Distributed vector search for Kubernetes | Free |
| VectorChord | PostgreSQL extension for scalable vector search | Free |
| sqlite-vec | Vector search inside SQLite | Free |
| Zilliz Cloud | Managed cloud version of Milvus | Freemium |

## Graph databases

For social networks, knowledge graphs, fraud detection, relationship analysis, and GraphRAG.

| Name | Use for | License |
| --- | --- | --- |
| Neo4j | Universal graph DB with Cypher | Freemium |
| Memgraph | Real-time graph analytics | Freemium |
| ArangoDB | Multi-model DB with graphs and documents | Freemium |
| Dgraph | Distributed graph DB | Freemium |
| JanusGraph | Scalable distributed graph store | Free |
| NebulaGraph | Large-scale graph storage | Freemium |
| TigerGraph | Enterprise graph analytics | Freemium |
| Amazon Neptune | AWS cloud graph DB | Paid |
| Apache AGE | Graph extension for PostgreSQL | Free |
| FalkorDB | Graph store for AI and GraphRAG | Freemium |
| Kùzu | Embedded graph DBMS; check project maintenance before choosing | Free |
| Stardog | Enterprise knowledge graphs and semantic data | Paid |
| GraphDB | RDF graphs, ontologies, and SPARQL | Freemium |
| Apache Jena | RDF tools and stores | Free |
| Oxigraph | RDF store on Rust | Free |

## Time series databases

For monitoring, IoT, telemetry, market quotes, and server metrics.

| Name | Use for | License |
| --- | --- | --- |
| InfluxDB | Metrics and time series storage | Freemium |
| TimescaleDB | PostgreSQL extension for time series | Freemium |
| QuestDB | High-speed financial and time data processing | Freemium |
| VictoriaMetrics | Scalable metrics storage | Freemium |
| Prometheus | Infrastructure monitoring with its own TSDB | Free |
| Apache IoTDB | Industrial IoT data | Free |
| TDengine | Telemetry and industrial monitoring | Freemium |
| OpenTSDB | Distributed time series storage | Free |
| RRDtool | Fixed-size cyclic metrics storage | Free |
| Grafana Mimir | Long-term distributed Prometheus metrics storage | Free |
| kdb+ | High-speed financial data analytics | Freemium |

## Distributed SQL and NewSQL

For high-load apps, horizontal scaling, and distributed transactions.

| Name | Use for | License |
| --- | --- | --- |
| CockroachDB | Fault-tolerant distributed SQL database | Freemium |
| YugabyteDB | Distributed PostgreSQL-compatible DBMS | Freemium |
| TiDB | Distributed MySQL-compatible DBMS for transactions and analytics | Freemium |
| Google Spanner | Globally distributed transactional DB | Freemium |
| Citus | Horizontal scaling for PostgreSQL | Free |
| Vitess | MySQL scaling through sharding | Free |
| YDB | Distributed SQL database for high-load services | Free |
| OceanBase | Distributed relational DB | Freemium |
| SingleStore | Transactional and analytical data processing | Freemium |
| Volt Active Data | High-speed transaction and event processing | Paid |
| CrateDB | Distributed SQL analytics of machine data | Freemium |

## Wide-column databases

For huge distributed datasets, mass event writes, and scalable services.

| Name | Use for | License |
| --- | --- | --- |
| Apache Cassandra | Distributed storage with high availability | Free |
| ScyllaDB | High-performance Cassandra-compatible DBMS | Freemium |
| Apache HBase | Scalable storage on top of Hadoop | Free |
| Google Bigtable | Cloud wide-column DB | Paid |
| Amazon Keyspaces | Managed Cassandra-compatible DB | Freemium |
| Apache Accumulo | Distributed storage with fine-grained access control | Free |

## Search engines and search stores

For full-text search, catalogs, logs, autocomplete, and filtering.

| Name | Use for | License |
| --- | --- | --- |
| Elasticsearch | Full-text search, logs, and analytics | Freemium |
| OpenSearch | Open search and analytics platform | Free |
| Meilisearch | Fast search for sites and catalogs | Freemium |
| Typesense | Fast search with typo tolerance | Freemium |
| Algolia | Cloud search for sites and online stores | Freemium |
| Apache Solr | Full-text search platform | Free |
| Manticore Search | Full-text search with a SQL interface | Free |
| Quickwit | Distributed search over logs and events | Free |
| ZincSearch | Compact full-text search engine | Free |
| Sonic | Lightweight search backend on Rust | Free |
| Tantivy | Embedded search library on Rust | Free |

## Multi-model databases

Combine several storage models in one DBMS.

| Name | Use for | License |
| --- | --- | --- |
| SurrealDB | Documents, graphs, SQL-like queries, and vector search | Freemium |
| OrientDB | Graph and document DB | Freemium |
| ArcadeDB | Graph, document, and key-value storage | Free |
| EdgeDB / Gel | Object-relational model on top of PostgreSQL | Freemium |
| MarkLogic | Documents, semantic graphs, and enterprise search | Paid |
| XTDB | SQL database with historical change storage | Free |

## Embedded and local stores

For desktop apps, CLI, mobile devices, and local storage without a server.

| Name | Use for | License |
| --- | --- | --- |
| RocksDB | High-performance key-value store | Free |
| LevelDB | Compact key-value store from Google | Free |
| LMDB | Fast transactional storage with memory mapping | Free |
| libSQL | SQLite fork with extra capabilities | Free |
| PGlite | PostgreSQL in the browser or Node.js via WebAssembly | Free |
| TinyDB | Compact document DB for Python | Free |
| BadgerDB | Embedded key-value DB for Go | Free |
| bbolt | Transactional key-value store for Go | Free |
| Pebble | LSM-based storage on Go | Free |
| redb | Embedded key-value DB on Rust | Free |
| Realm | Local object databases for mobile apps; check the specific SDK status | Free |
| ObjectBox | Object DB for mobile and edge apps | Freemium |
| RxDB | Reactive client DB with sync | Freemium |
| Dexie.js | Convenient wrapper over browser IndexedDB | Freemium |

## Cloud databases and Database-as-a-Service

For running apps without maintaining database infrastructure yourself.

| Name | Use for | License |
| --- | --- | --- |
| Supabase | PostgreSQL, auth, API, and Storage | Freemium |
| Neon | Serverless PostgreSQL with database branching | Freemium |
| Turso | Cloud SQLite-compatible infrastructure | Freemium |
| PlanetScale | Managed scalable SQL databases | Paid |
| MongoDB Atlas | Managed MongoDB | Freemium |
| Upstash | Serverless Redis-compatible storage and vector search | Freemium |
| Aiven | Managed PostgreSQL, MySQL, Kafka, and other systems | Freemium |
| Amazon RDS | Managed relational databases on AWS | Paid |
| Amazon Aurora | Managed MySQL/PostgreSQL-compatible DBMS | Paid |
| Google Cloud SQL | Managed SQL databases on Google Cloud | Paid |
| Google AlloyDB | High-performance managed PostgreSQL | Paid |
| Azure SQL Database | Cloud SQL Server-compatible DB | Freemium |
| Cloudflare D1 | Serverless SQLite for edge apps | Freemium |
| Xata | Cloud PostgreSQL platform | Freemium |
| Railway | App and database deployment | Paid |

## Geospatial databases

For maps, geolocation, routes, delivery, and GIS.

| Name | Use for | License |
| --- | --- | --- |
| PostGIS | Spatial extension for PostgreSQL | Free |
| SpatiaLite | Geospatial extension for SQLite | Free |
| Tile38 | Real-time geolocation and geofences | Free |
| GeoMesa | Distributed geospatial analytics | Free |
| Apache Sedona | Spatial processing of big data | Free |
| DuckDB Spatial | Geospatial analytics inside DuckDB | Free |

## Event stores and event history

For Event Sourcing, CQRS, audit, and restoring system state.

| Name | Use for | License |
| --- | --- | --- |
| KurrentDB | Specialized event DB, formerly EventStoreDB | Freemium |
| Marten | Document store and Event Sourcing on PostgreSQL for .NET | Free |
| Axon Server | Event Sourcing and CQRS infrastructure | Freemium |
| immudb | DB with cryptographic verification of history integrity | Freemium |
| Datomic | DB with immutable fact history | Freemium |
| Apache Kafka | Distributed event log, not a classic DBMS | Free |
| Redpanda | Kafka-compatible streaming platform | Freemium |

## Specialized financial stores

| Name | Use for | License |
| --- | --- | --- |
| TigerBeetle | Specialized financial transaction DB | Free |
| LedgerDB | Operation logs with verifiable integrity | Paid |
| Formance | Financial ledger and double-entry platform | Freemium |

## Database catalogs and comparisons

| Name | Use for |
| --- | --- |
| DB-Engines | DBMS ranking and classification |
| Database of Databases | Large encyclopedia of databases |
| DB-Engines Comparison | Characteristics of different DBMS |
| Awesome Databases | GitHub collection of databases |
| ClickBench | Analytical DBMS performance comparison |
| OpenBenchmarking | System performance testing |
| VectorDBBench | Vector store benchmarks |
| Jepsen | Research on distributed system correctness |
