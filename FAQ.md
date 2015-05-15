* I want more complex queries with like ordering

> You can query directly from backend mongodb, but remember the query is __readonly__ and __non-realtime__.
See [access backend mongodb](https://github.com/rain1017/memdb/wiki/API-Reference#access-backend-mongodb).

* Error: You are not in any transaction scope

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
