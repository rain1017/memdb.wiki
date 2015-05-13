## Common

### API Calling Rule
__Unless explicitly stated, all API is async and returns a promise__

You can use generator on node v0.12+ with --harmony option
```js
var conn = yield memdb.connect();
```
Or use promise on previous node version
```js
memdb.connect().then(function(conn){
    // use conn here
});
```
The following is __incorrect__
```js
var conn = memdb.connect(); //DO NOT DO THIS!
```

## memdb
Index library of memdb
```js
var memdb = require('memdb');
```

#### memdb.startServer(opts)
Start a memdb shard with in-process mode (server and client run in the same process)

* `opts` - configuration for the shard
```js
{
    //shard Id (Must unique and immutable for each shard)
    shard : 's1',
    // Center backend storage, must be same for all shards
    backend : {engine : 'mongodb', url : 'mongodb://localhost/memdb-test'},
    // Center redis used for backendLock, must be same for all shards
    redis : {host : '127.0.0.1', port : 6379},
    // Redis data replication (for current shard)
    slave : {host : '127.0.0.1', port : 6379, db : 1},
};
```

```js
yield memdb.startServer({
});
```

#### memdb.stopServer()
Stop the memdb server

```js
yield memdb.stopServer();
```

#### memdb.connect([opts]) -> connection
Connect to memdb server

* `opts` (Optional) - If opts is not specified, connect to in-process server, otherwise connect to standalone server
```js
{ 
   host : '127.0.0.1',
   port : 3000,
}
```
* Returns: `connection`

```js
var conn = yield memdb.connect(opts);
```

#### memdb.autoConnect(opts) -> autoConnection
Get autoConnection to memdb server

* `opts` (Optional) - If opts is not specified, connect to in-process server, otherwise connect to standalone server
```js
{ 
   host : '127.0.0.1',
   port : 3000,
}
```
* Returns: `autoConnection`

```js
var autoconn = yield memdb.autoConnect(opts);
```

#### memdb.goose -> mdbgoose (sync)
Get mdbgoose instance

* Returns: `mdbgoose`
```js
var mdbgoose = memdb.goose;
```

## Connection
connection to memdb server
```js
var conn = yield memdb.connect();
```

#### conn.collection(name) -> collection (sync)
Get one collection

* `name` - Collection name
* Returns: `collection`

```js
var collection = conn.collection('player');
```

#### conn.commit()
Commit changes

```js
yield conn.commit();
```

#### conn.rollback()
Rollback changes

```js
yield conn.rollback();
```

#### conn.close()
Close connection

```js
yield conn.close();
```

## AutoConnection
autoConnection to memdb server
```js
var autoconn = memdb.autoConnect();
```

#### autoconn.collection(name) -> collection (sync)
Get one collection

* `name` - collection name
```js
var collection = yield autoconn.collection('player');
```

#### autoconn.transaction(func) -> result
Execute func in a transaction, auto commit on success or rollback on error
The code inside func must domain safe

* `func` - The function to execute, it must return a promise
* Returns - return which func returns

```js
try
{
    var ret = yield autoconn.transaction(Promise.coroutine(function*(){
        // Make queries here
        yield autoconn.collection('player').insert({_id : 1, name : 'rain'});
        yield autoconn.collection('player').find(1);
    }));
}
catch(err){
    // Handle error
}
```

#### autoconn.close()
Close autoConnection

```js
yield autoconn.close();
```

## Collection
collection of documents
```
var coll = conn.collection(name);
```

#### coll.find(queryOrId[, fields][, opts]) -> document(s)
Find documents based on query.

* `query` - Query or id. Only field-value pair is supported in query, others operations (like sorting, comparing) are not supported. If you specify a query, make sure the fields used in the query is declared as index, query not using index is treated as error.
```js
{field : value} 
```

* `fields` - fields to return
```js
'field1 field2' // return field1 and field2
{key : true} // return key only
{key : false} // exclude key only
```

* `opts` - Find options
 - `opts.lock` - true/false. Lock the returned documents. This is extremely useful when you will do updates based on the value of document just 'find'. You can call `coll.findLocked` to do the same thing.
 - `opts.limit` - number. Limit number of returned documents.
```js
{
    lock : true;
    limit : 10;
}
```

* Returns: `document` for id, `[document]` for query

Example:
```
var doc = yield coll.find(id);

var doc = yield coll.find(id, 'field');

var doc = yield coll.find(id, {field : false});

var doc = yield coll.find(id, null, {lock : true});

var docs = yield coll.find({field : value});
```
