## Common

### API Calling Rule
__Unless explicitly stated, all API is async and returns a promise__

You can use generator on node v0.12+ with --harmony option
```
var conn = yield memdb.connect();
```
Or use promise on previous node version
```
memdb.connect().then(function(conn){
    // use conn here
});
```
The following is __incorrect__
```
var conn = memdb.connect(); //DO NOT DO THIS!
```

## memdb
Index library of memdb
```
var memdb = require('memdb');
```

#### startServer(opts)
Start a memdb shard with in-process mode (server and client run in the same process)

* `opts` - configuration for the shard
```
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

```
yield memdb.startServer({
});
```

#### stopServer()
Stop the memdb server

```
yield memdb.stopServer();
```

#### connect([opts]) -> connection
Connect to memdb server

* `opts` (Optional) - If opts is not specified, connect to in-process server, otherwise connect to standalone server
```
{ 
   host : '127.0.0.1',
   port : 3000,
}
```
* Returns: `connection`

```
var conn = yield memdb.connect(opts);
```

#### autoConnect(opts) -> autoConnection
Get autoConnection to memdb server

* `opts` (Optional) - If opts is not specified, connect to in-process server, otherwise connect to standalone server
```
{ 
   host : '127.0.0.1',
   port : 3000,
}
```
* Returns: `autoConnection`

```
var autoconn = yield memdb.autoConnect(opts);
```

#### goose -> mdbgoose (Sync)
Get mdbgoose instance

```
var mdbgoose = memdb.goose;
```