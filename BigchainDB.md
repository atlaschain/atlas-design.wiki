### BigchainDB

##### BigchainDB is not production-ready. You can use it to build a prototype or proof-of-concept (POC); 

A decentralized database, at scale. It points to performance of 1 million writes per second throughput, storing petabytes of data, and sub-second latency. Scalable capacity means that legally binding con- tracts and certificates may be stored directly on the blockchain database. The permissioning system enables configurations ranging from private enterprise blockchain databases to open, public blockchain databases. BigchainDB is complementary to decentralized processing platforms like Ethereum, and decentralized file systems like InterPlanetary File System (IPFS).

### BigchainDB - node, cluster and federation.
* Node is a machine or set of closely-linked machines running RethinkDB Server, controlled by one person or organization.
* A set of BigchainDB nodes can connect to each other to form a cluster. Cluster contains one logical RethinkDB datastore.
* People and organizations that run the nodes in a cluster belong to a federation

### Decentralized
Each node in a BigchainDB cluster is owned and controlled by a different person or organization. Even if the cluster lives within one organization, it’s still preferable to have each node controlled by a different person or subdivision.
The actual data is decentralized in that it doesn’t all get stored in one place. Each federation node stores the primary of one shard and replicas of some other shards. (A shard is a subset of the total set of documents.) Sharding and replication are handled by RethinkDB. Every node has its own locally-stored list of the public keys of other federation members.

### Vulnerability?
RethinkDB has an “admin” user which can’t be deleted and which can make big changes to the database, such as dropping a table. But RethinkDB admin user can’t transfer assets, The only way to create a valid transfer transaction is to fulfill the current (crypto) conditions on the asset, and the admin user can’t do that because the admin user doesn’t have the necessary private keys (or preimages, in the case of hashlock conditions). They’re not stored in the database.
