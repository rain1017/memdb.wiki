<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Prerequisites](#prerequisites)
  - [Node.js >= v0.10](#nodejs--v010)
  - [Redis](#redis)
  - [MongoDB](#mongodb)
- [Architecture](#architecture)
  - [MemDB Shard](#memdb-shard)
  - [MemDB Client](#memdb-client)
  - [Global Backend Storage (MongoDB)](#global-backend-storage-mongodb)
  - [Global Locking (Redis)](#global-locking-redis)
  - [Global Event (Redis)](#global-event-redis)
  - [Shard Replica (Redis)](#shard-replica-redis)
  - [Frontend Server](#frontend-server)
- [Database Concepts](#database-concepts)
  - [Document](#document)
  - [Collection](#collection)
  - [Connection](#connection)
  - [AutoConnection](#autoconnection)
  - [Concurrency/Locking/Transaction](#concurrencylockingtransaction)
  - [Query and index](#query-and-index)
    - [Index update](#index-update)
  - [In-process mode VS standalone mode](#in-process-mode-vs-standalone-mode)
    - [In-process mode](#in-process-mode)
    - [Standalone mode](#standalone-mode)
  - [Mdbgoose](#mdbgoose)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Prerequisites

### Node.js >= v0.10

We assume you're already familiar with [node.js](http://nodejs.org/). 

In addition, you should have some understanding on promise based async programming, see [bluebird](https://github.com/petkaantonov/bluebird) for detail. 

Some samples require node >= v0.12 with --harmony option, although this is not required by memdb, we strongly recommend you use generator in client code. [how-to-generators](https://strongloop.com/strongblog/how-to-generators-node-js-yield-use-cases/)

### Redis

You should have have [redis](http://redis.io/) installed

### MongoDB

You should have [mongodb](http://mongodb.org/) installed. 

Understanding mongodb can help you get quick started, since many concepts in memdb is quite similiar.


## Architecture

![architecture](images/architecture.png)

The chart above is a typical architecture of a memdb server cluster.

### MemDB Shard

A shard is a node (the unit for scaling) in the MemDB cluster.

Each shard hold a part of data in local memory (just like cache). Data has been accessed is held in local memory until being requested by other shard (or when memory is low).

When the data being requested is already in this shard, a fast in memory operation will be made. Otherwise, the shard will first sync the data from the current holder shard (or from backend storage if no shard owns the data). 

You should always access same data from the same shard if possible, which will maximize the performance.

### MemDB Client

The MemDB client is where you write your server business logic. Client and shard is a 1-1 relationship (Although you're not forced to do this). 

If you use nodejs as server language, it's recommended to put client and shard in the same node process by using in-process mode. If you use other programming language, put them in the same server.

### Global Backend Storage (MongoDB)

Center persistent storage, data in all shards will be eventually persistented to backend storage.

Currently only MongoDB is supported for backend engine.

You can use [mongodb sharding](http://docs.mongodb.org/manual/tutorial/deploy-shard-cluster/) to horizontally scale up backend capacity. Just use _id as sharding key for every collection.

### Global Locking (Redis)

Internal use for global locking mechanism, based on Redis.

You can use [redis partitioning](http://redis.io/topics/partitioning) to horizontally scale up capacity.

### Global Event (Redis)

Internal use for global event mechanism, based on Redis.

### Shard Replica (Redis)

Each shard use one redis as data replication. You can add more (redis replication)[http://redis.io/topics/replication] too the slave.

All commited data can be restored after shard failure.

### Frontend Server

Frontend server is not a part of MemDB, it must be implemented properly.
 
Frontend server connect directly to user client side, it can be a nginx server, or connectors of game server, whatever. The job of frontend server is to do load balancing and routing. Remember, MemDB maximize performance when you __always access the same data from the same shard__, so the goal of routing algorithm is to make sure (if possible) the API accessing the same data is always being routed to the same backend server (In a typical game server scenario, using areaId as routing key is a good option).

## Database Concepts

### Document

Document is like mongodb's document or mysql's row.

Document is just json, data in document must be json serializable. Number, String, Boolean, Array and Dict are supported, other type is not supported.

Document size is limited to 1MB after json serialization, large document is not recommended.

### Collection

One collection of documents, like mongodb's collection or mysql's table.

### Connection

A connection to shard, like traditional database's connection.

Due to node's async nature, connection is not concurrency safe, DO NOT share connection in different API handlers which may run concurrently, we suggest you use AutoConnection instead.

```js
var conn = yield memdb.connect();
yield conn.collection('player').find(id);
```

### AutoConnection

AutoConnection manages a pool of connections, pick one connection for each transaction, and auto commit on transaction complete or rollback on failure.

AutoConnection use [domain](nodejs.org/api/domain.html) (to determine which transaction scope you're currently in). User must ensure the code in transaction scope is domain safe.

Please put each API request handler in one transaction, therefore the request will be processed in one connection and guarded with transaction.

```js
var autoconn = yield memdb.autoConnect();

// Start one transaction
yield autoconn.transaction(Promise.coroutine(function*(){
    // *** This is the transaction scope ***
    // Make sure domain won't changed
        
    yield autoconn.collection('player').insert({...});
    // more queries

    // ***************
}));
```

When using [standalone mode](#standalone-mode), autoConnection manages the connections to multiple shards, and you should specify shardId for each transaction.

```js
var shards = {
    s1 : {host : '127.0.0.1', port : 3000},
    s2 : {host : '127.0.0.1', port : 3001},
};

var autoconn = yield memdb.autoConnect({shards : shards});

// Start transaction on shard s1
yield autoconn.transaction(func, 's1');

// Start another transaction in shard s2
yield autoconn.transaction(func, 's2');
```


### Concurrency/Locking/Transaction

Locking is based on document.

One connection will hold the lock to any docs queried from memdb using find/insert/remove/update (except findReadOnly).

All locks held by a connection will be released after commit or rollback.

All changes (after last commit) is not visible to other connections until being commited.

All changes (after last commit) will be discarded after rollback or closing a connection without commit.

If any error accured, the entire transaction will be rolledback immediately.

### Query and index

Memdb use simple hash based index which support basic querying, since complex query in a transactional distributed system is much too complicate. 

Memdb query and index has the following rules:
* Each query must be key-value pair, query require value comparing (sort, $gt) is not supported. Compound index or unique index is supported.
* The keys used in query must be configured as index, query not using index is treated as error. 
* Index is defined in database [collection config](API-Reference#collection-config). You must make sure that all shard use the same index config, and the index can not be changed when any shard is running.
* The doc count which has same index value is limited, so index on 'boolean' or 'enum' is discouraged and can cause performance issue.

#### Index update
To update index in a non-empty database, you should first shutdown all shards, and then run [offline scripts](API-Reference#rebuildindexbackendconf-collname-keys-opts) to rebuild index.


### In-process mode VS standalone mode

MemDB support two running mode: in-process and standalone. 

#### In-process mode

MemDB is used as a library and started by library caller. Both client and server is in the same node process, which can maximize performance. You can use this mode as long as your client is written with node.js. This mode is recommended.

![inprocess](images/inprocess.png)

#### Standalone mode

MemDB is started as a socket server, the client should use socket to communicate with server (like other database). This mode is more flexible and support clients from other programming languages, but at a cost of performance penalty on network transfering. Use this mode when you need to access database from other programming languages or you need more flexibility on deployment.

![standalone](images/standalone.png)

### Mdbgoose

Mdbgoose is the 'mongoose' for memdb, actually its modified from [mongoose](http://mongoosejs.com/). You can leverage must power of mongoose for object modeling, just use it like you were using mongoose!