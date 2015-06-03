* __SyntaxError: Unexpected token *__

> The code contains generator, you should use node >= v0.12 with --harmony option

* __Do complex queries (like ordering)__

> You can query directly from backend mongodb, but remember the query is __readonly__ and __non-realtime__.
See [access backend mongodb](https://github.com/rain1017/memdb/wiki/API-Reference#access-backend-mongodb).

* __Batch update a lot of data__

> Memdb does not support complex cross-shard queries (like find all docs). However, you can directly update backend mongodb as long as all shards are shutdown. DO NOT modify backend mongodb while any shard is running.

* __Update index on existing data__

> You should first shutdown all shards, and then run offlinescripts to rebuild index (depend on the change), then update collection index config.

* __Error: You are not in any transaction scope__

> Any query by autoconnection or mdbgoose must be guarded with transaction, see [autoconn.transaction](#autoconntransactionfunc---result). Make sure you make every query inside the transaction scope (before the main promise is resolved or rejected), this bug is usually caused by forgetting write 'yield' or 'return' before a promise.
```js
// Oops! not in any transaction
yield Model.find(id); 
```
```js
mdbgoose.transaction(function(){
    // Oops! yield is missing
    Model.find(id); 
});
```
```js
yield mdbgoose.transaction(function(){
    // This is correct
    yield Model.find(id); 
});
```

* __Client for other programming language__

> You can use [standalone mode](Database-Concepts#standalone-mode). MemDB will start as a socket.io server, then you can access it from other languages. Currently only node.js client is implemented, feel free to write your own languages client!
