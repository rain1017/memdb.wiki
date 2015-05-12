### Document

Document is like mongodb's document or mysql's row.

Document is just json, data in document must be json serializable. Number, String, Boolean, Array and Dict are supported, other type is not supported.

### Collection

One collection of documents, like mongodb's collection or mysql's table.

### Connection

A connection to shard, like traditional database's connection.

Due to node's async nature, connection is not concurrency safe, DO NOT share connection in different API handlers which may run concurrently, we suggest you use AutoConnection instead.

```
var conn = yield memdb.connect();
yield conn.collection('player').find(id);
```

### AutoConnection

AutoConnection manages a pool of connections, pick one connection for each transaction, and auto commit on transaction complete or rollback on failure.

AutoConnection use [domain](nodejs.org/api/domain.html) (to determine which transaction scope you're currently in). User must ensure the code in transaction scope is domain safe.

Please put each API request handler in one transaction, therefore the request will be processed in one connection and guarded with transaction.

```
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

### Concurrency/Locking/Transaction

Locking is based on document.

One connection will try to hold the lock when write (insert/remove/update) to a doc.

All locks held by a connection will be released after commit or rollback.

All changes (after last commit) is not visible to other connections until being commited.

All changes (after last commit) will be discarded after rollback or closing a connection without commit.

If any error accured, the entire transaction will be rolledback immediately.

### Query and index

Memdb use hash based index. 

Each query must have some index to use (except by _id), query not using index is treated as error.

Compound index or unique index is supported.

Value comparing (like sorting, $lt, $gt) is not supported.

The doc count which has same index value is limited, so index on 'boolean' or 'enum' is not a good idea.

### In-process mode VS standalone mode

MemDB support two running mode: in-process and standalone. 

#### In-process mode

MemDB is used as a library and started by library caller. Both client and server is in the same node process, which can maximize performance. You can use this mode as long as your client is written with node.js. This mode is recommended.

#### Standalone mode

MemDB is started as a socket server, the client should use socket to communicate with server (like other database). This mode is more flexible and support clients from other programming languages, but at a cost of performance penalty on network transfering. Use this mode when you need to access database from other programming languages or you need more flexibility on deployment.

### Mdbgoose

Mdbgoose is the 'mongoose' for memdb, actually its modified from [mongoose](http://mongoosejs.com/). You can leverage must power of mongoose for object modeling, just use it like you were using mongoose!