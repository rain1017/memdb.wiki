<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [API Convention](#api-convention)
- [memdb](#memdb)
    - [memdb.startServer(opts)](#memdbstartserveropts)
    - [memdb.stopServer()](#memdbstopserver)
    - [memdb.connect([opts]) -> connection](#memdbconnectopts---connection)
    - [memdb.autoConnect(opts) -> autoConnection](#memdbautoconnectopts---autoconnection)
    - [memdb.goose -> mdbgoose (sync)](#memdbgoose---mdbgoose-sync)
- [Connection](#connection)
    - [conn.collection(name) -> collection (sync)](#conncollectionname---collection-sync)
    - [conn.commit()](#conncommit)
    - [conn.rollback()](#connrollback)
    - [conn.close()](#connclose)
- [AutoConnection](#autoconnection)
    - [autoconn.collection(name) -> collection (sync)](#autoconncollectionname---collection-sync)
    - [autoconn.transaction(func[, shardId]) -> result](#autoconntransactionfunc-shardid---result)
    - [autoconn.close()](#autoconnclose)
- [Collection](#collection)
    - [Collection config](#collection-config)
    - [coll.find(queryOrId[, fields][, opts]) -> document(s)](#collfindqueryorid-fields-opts---documents)
    - [coll.insert(docs) -> [doc._id]](#collinsertdocs---doc_id)
    - [coll.update(queryOrId, modifier, opts) -> count](#collupdatequeryorid-modifier-opts---count)
    - [coll.remove(queryOrId) -> count](#collremovequeryorid---count)
    - [coll.findOne(queryOrId[, fields][, opts]) -> document](#collfindonequeryorid-fields-opts---document)
    - [coll.findById(id[, fields][, opts]) -> document](#collfindbyidid-fields-opts---document)
    - [coll.findReadOnly(queryOrId[, fields][, opts]) -> document(s)](#collfindreadonlyqueryorid-fields-opts---documents)
    - [coll.findOneReadOnly(queryOrId[, fields][, opts]) -> document](#collfindonereadonlyqueryorid-fields-opts---document)
    - [coll.findByIdReadOnly(id[, fields][, opts]) -> document](#collfindbyidreadonlyid-fields-opts---document)
- [mdbgoose](#mdbgoose)
  - [API Changes](#api-changes)
    - [Bluebird Promisified API](#bluebird-promisified-api)
    - [mdbgooose.connect(opts)](#mdbgoooseconnectopts)
    - [mdbgoose.disconnect()](#mdbgoosedisconnect)
    - [mdbgoose.transaction(func[, shardId]) -> result](#mdbgoosetransactionfunc-shardid---result)
    - [mdbgoose.genCollectionConfig() -> collectionsConfig (sync)](#mdbgoosegencollectionconfig---collectionsconfig-sync)
    - [Model.find](#modelfind)
    - [Model.findOne](#modelfindone)
    - [Model.findById](#modelfindbyid)
    - [Model.findReadOnly](#modelfindreadonly)
    - [Model.findOneReadOnly](#modelfindonereadonly)
    - [Model.findByIdReadOnly](#modelfindbyidreadonly)
    - [The following API is removed](#the-following-api-is-removed)
  - [Schema](#schema)
    - [Indexes](#indexes)
      - [indexIgnore](#indexignore)
    - [Types](#types)
  - [Queries](#queries)
  - [Access backend MongoDB](#access-backend-mongodb)
- [StandAlone Mode](#standalone-mode)
    - [Command line arguments](#command-line-arguments)
    - [memdb.json](#memdbjson)
- [Offline Scripts](#offline-scripts)
    - [rebuildIndex(backendConf, collName, keys, opts)](#rebuildindexbackendconf-collname-keys-opts)
    - [dropIndex(backendConf, collName, keys)](#dropindexbackendconf-collname-keys)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### API Convention
__Unless explicitly stated, all API is async and returns a [bluebird](https://github.com/petkaantonov/bluebird) promise__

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
```js
var memdb = require('memdb');
```

#### memdb.startServer(opts)
Start a memdb shard with [in-process mode](Guide#in-process-mode)

* `opts.shard` - shardId. Must unique and immutable for each shard
* `opts.backend` - Global backend storage, all shards must connect to the same mongodb (or mongodb cluster)
```js
{
    engine : 'mongodb', // Currently only support mongodb
    url : 'mongodb://localhost/memdb-test', // mongodb connect string
    options : {...} // mongodb connect options
}
```
* `opts.locking` - Global redis for locking, all shards must connect to the same redis (or redis cluster)
```js
{host : '127.0.0.1', port : 6379, db : 0}
```
* `opts.event` - Global redis for event, all shards must connect to the same redis
```js
{host : '127.0.0.1', port : 6379, db : 0}
```
* `opts.slave` - Data replication redis, one redis instance per shard
```js
{host : '127.0.0.1', port : 6379, db : 1}
```
* `opts.collections`(Optional) - `{collectionName : config}`. Please refer to [collection config](#collection-config)
* `opts.persistentDelay`(Optional) - number in ms, default 60,000. Delay for flush changes to backend storage, set it to large value to improve performance if the data delay in backend storage is not an issue.
* `opts.idleTimeout`(Optional) - number in ms, default 600,000. Idle time before document is removed from memory. Larger value can improve performance but use more memory. Set it to large value if the documents accessed via this hard is limited. Do not access too many different documents in a short time, which may exhault memory and trigger heavy GC operation.
* `opts.memoryLimit`(Optional) - number in MB, default 1024. GC will be triggered when memory usage reach this limit. GC can be very heavy, please adjust idleTimeout to avoid GC.
* `opts.backendLockRetryInterval`(Optional) - number in ms. Retry interval for shard request a doc which currently owned by other shards. Recommend 50ms for <=32 shards, 100ms for 32-128 shards, 200ms for >=128 shards
* `opts.disableSlave`(Optional) - true/false. Disable redis replica, DO NOT turn on this in production.

Example
```js
yield memdb.startServer({
    shard : 's1',
    backend : {engine : 'mongodb', url : 'mongodb://localhost/memdb-test'},
    redis : {host : '127.0.0.1', port : 6379},
    slave : {host : '127.0.0.1', port : 6379, db : 1},
});
```

#### memdb.stopServer()
Stop the memdb server

```js
yield memdb.stopServer();
```

#### memdb.connect([opts]) -> connection
Connect to memdb server

* `opts` (Optional) - Connect to in-process server If opts is not specified, otherwise connect to standalone server
```js
{ 
   host : '127.0.0.1',
   port : 3000,
}
```
* Returns: `connection`

Example
```js
// Connect to in-process server
var conn = yield memdb.connect();

// Connect to standalone server
var conn = yield memdb.connect({host : '127.0.0.1', port : 3000});
```

#### memdb.autoConnect(opts) -> autoConnection
Get autoConnection to memdb server

* `opts.shards` (Optional) - Connect to in-process server If opts.shards is not specified, otherwise connect to standalone servers
```js
{
    shardId1 : {host : '127.0.0.1', port : 3000},
    shardId2 : {host : '127.0.0.1', port : 3001},    
}
```
* Returns: `autoConnection`

Example
```js
// Connect to in-process server
var autoconn = yield memdb.autoConnect();

// Connect to standalone server
var shards = {
    s1 : {host : '127.0.0.1', port : 3000},
    s2 : {host : '127.0.0.1', port : 3001},
};
var autoconn = yield memdb.autoConnect({shards : shards});
```

#### memdb.goose -> mdbgoose (sync)
Get [mdbgoose](#mdbgoose) instance

* Returns: `mdbgoose`
```js
var mdbgoose = memdb.goose;
```

## Connection
[connection](Guide#connection) to memdb server
```js
var conn = yield memdb.connect();
```

#### conn.collection(name) -> collection (sync)
Get [collection](Guide#collection) by name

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
[autoConnection](Guide#autoconnection) to memdb server
```js
var autoconn = memdb.autoConnect();
```

#### autoconn.collection(name) -> collection (sync)
Get [collection](Guide#collection) by name

* `name` - collection name
```js
var collection = yield autoconn.collection('player');
```

#### autoconn.transaction(func[, shardId]) -> result
Execute func in a [transaction](Guide#concurrencylockingtransaction), auto commit on success or rollback on error.

The code inside func must be (domain)[https://nodejs.org/api/domain.html] safe.

* `func` - The function to execute, it must return a promise
* shardId - Specify shard to execute (Required in standalone mode)
* Returns: return whatever func returns

Generator style
```js
try{
    var player = yield autoconn.transaction(Promise.coroutine(function*(){
        // Make queries here
        yield autoconn.collection('player').insert({_id : 1, name : 'rain'});
        return yield autoconn.collection('player').find(1);
    }));
}
catch(err){
    // Handle Error
}
```

Promise style
```js
return autoconn.transaction(function(){
    return Promise.try(function(){
        return autoconn.collection('player').insert({_id : 1, name : 'rain'});
    })
    .then(function(){
        return autoconn.collection('player').find(1);
    });
})
.then(function(ret){
    // ret is player
}, function(err){
    // Handle error
});
```

Standalone mode
```js
yield autoconn.transaction(func, shardId);
```


#### autoconn.close()
Close autoConnection

```js
yield autoconn.close();
```

## Collection
[Collection](Guide#collection) of documents
```
var coll = conn.collection(name); //Sync API
```

#### Collection config
Config for each collection, such as index information. Collection config is passed to startServer opts on server start.

* `indexes` - [index, index]
 - `index.keys` - [key]. fields to index, you can specify compound index.
 - `index.unique` - true/false. Unique constraint for the index. 
 - `index.valueIgnore` - {key : [value]}. Values that exclude from index. [Explanation](Guide#query-and-index).

Example
```js
{
    "indexes" : [
        {
            "keys" : ["areaId"],
            "unique" : false,
            "valueIgnore" : {
                "areaId" : ["", -1]
            }
        },
        {
            "keys" : ["deviceType", "deviceId"], //A compound index
            "unique" : true
        }
    ]
}
```

#### coll.find(queryOrId[, fields][, opts]) -> document(s)
Find documents based on query.

* `queryOrId` - Query or id. Only field-value pair is supported in query, others operations (like sorting, comparing) are not supported. If you specify a query, make sure the field combination used in the query is declared as index, query not using index is treated as error.
```js
{_id : 1}; //OK!
{name : 'rain', age : 30}; //OK only if 'name' and 'age' is declared as compound index
{age : {$gte : 30}}; //Error! not supported
```

* `fields` - fields to return
```js
'field1 field2' // return field1 and field2
{key : true} // include key
{key : false} // exclude key
```

* `opts` - Find options
 - `opts.readonly` - true/false (false by default). Find in readonly mode, optimized for performance. It's suite for loading resources that changes less often. Please note that the returned document may not up-to-date, and you can not modify the returned document. You can call `coll.findReadOnly` to do the same thing.
 - `opts.limit` - number. Limit number of returned documents. 

```js
{
    readonly : true,
    limit : 10,
}
```

* Returns: `document` for id, `[document]` for query

Example:
```js
var doc = yield coll.find(id);

var doc = yield coll.find(id, 'field');

var doc = yield coll.find(id, {field : false});

var doc = yield coll.find(id, null, {readonly : true});

var docs = yield coll.find({field : value});
```

#### coll.insert(docs) -> [doc._id]
Insert documents to collection

* `docs` - doc or [doc]. A doc._id will be generated if you don't specify one.
* Returns: `[doc._id]`

Example
```js
yield coll.insert({_id : 1, name : 'rain'});

var ids = yield coll.insert([{name : 'rain'}, {name : 'snow'}]);
```

#### coll.update(queryOrId, modifier, opts) -> count
Update document

* `queryOrId` - Refer to [coll.find](#collfindqueryorid-fields-opts---documents)
* `modifier` - Modifiers
 - doc - replace with the new doc
 - `modifier.$set` - set the specified fields
 - `modifier.$unset` - remove the specified fields
 - `modifier.$inc` - inc a field by value, create one if not exists
 - `modifier.$push` - push a item into array, create new array if not exists
 - `modifier.$addToSet` - push a item into array if not duplicate
 - `modifier.$pop` - pop a item from array
 - `modifier.$pull` - pull a item from array by value
```js
yield coll.update(query, doc);

yield coll.update(query, {$set : {field : value}});

yield coll.update(query, {$unset : {field : true}});

yield coll.update(query, {$inc : {field : 5});

yield coll.update(query, {$push : {field : item}});

yield coll.update(query, {$addToSet : {field : item}});

yield coll.update(query, {$pop : {field : true}});

yield coll.update(query, {$pull : {field : value}});
```

* `opts` - Options
 - `opts.upsert` - Insert if not exists, update if exists
```js
yield coll.update(query, doc, {upsert : true});
```
* Returns: count of updated

__NOTE__: DO NOT put large array in a document, which will slow down performance.

#### coll.remove(queryOrId) -> count
Remove documents

* `queryOrId` - Refer to [coll.find](#collfindqueryorid-fields-opts---documents)
* Returns: count of removed

```js
yield coll.remove(query);
```

#### coll.findOne(queryOrId[, fields][, opts]) -> document
Equals to (yield [coll.find](#collfindqueryorid-fields-opts---documents)(queryOrId, fields, opts))[0];

#### coll.findById(id[, fields][, opts]) -> document
Equals to [coll.find](#collfindqueryorid-fields-opts---documents)(id, fields, opts);

#### coll.findReadOnly(queryOrId[, fields][, opts]) -> document(s)
Equals to [coll.find](#collfindqueryorid-fields-opts---documents)(queryOrId, fields, {readonly : true});

#### coll.findOneReadOnly(queryOrId[, fields][, opts]) -> document
Equals to (yield [coll.find](#collfindqueryorid-fields-opts---documents)(queryOrId, fields, {readonly : true}))[0];

#### coll.findByIdReadOnly(id[, fields][, opts]) -> document
Equals to [coll.find](#collfindqueryorid-fields-opts---documents)(id, fields, {readonly : true});


## mdbgoose
The 'mongoose' for memdb.

Mdbgoose is modified from mongoose, so most mongoose API also work in mdbgoose, we just list the difference here. If you want to know how to work with mongoose, please refer to [mongoose official doc](http://mongoosejs.com/docs/index.html)

```js
var mdbgoose = require('memdb').goose;
```

### API Changes

#### Bluebird Promisified API
Mongoose doesn't support [bluebird promise](https://github.com/petkaantonov/bluebird), so we wrap each API suffixed by 'Async' which return a bluebird promise, as below.
```js
yield doc = Model.findAsync(id);
yield doc.saveAsync();
```
DO NOT use the old callback style
```js
Model.find(id, function(err, ret){ 
    // Bad Practise
});
```

#### mdbgooose.connect(opts)
Specify the target servers, you must call connect before start any transaction.
Please refer to [memdb.autoConnect](#memdbautoconnectopts---autoconnection)

```js
// In-process server
yield mdbgoose.connectAsync();

// Stand-alone server
var shards = {
    s1 : {host : '127.0.0.1', port : 3000},
    s2 : {host : '127.0.0.1', port : 3001},
};

yield mdbgoose.connectAsync({shards : shards});
```

#### mdbgoose.disconnect()
Disconnect from memdb server

```js
yield mdbgoose.disconnectAsync();
```

#### mdbgoose.transaction(func[, shardId]) -> result
Execute func in a transaction, please refer to [autoconn.transaction](#autoconntransactionfunc-shardid---result)

```js
yield mdbgoose.transactionAsync(P.coroutine(function*(){
    var doc = yield Model.findAsync(...);
    yield doc.saveAsync();
}));
```

#### mdbgoose.genCollectionConfig() -> collectionsConfig (sync)
Parse memdb collections config from mdbgoose schema. This is useful when you want to define indexes in schema.

```js
var config = {...};
config.collections = mdbgoose.genCollectionConfig();
yield memdb.startServer(config);
```

#### Model.find
Please refer to [coll.find](#collfindqueryorid-fields-opts---documents)

#### Model.findOne
Please refer to [coll.findOne](#collfindonequeryorid-fields-opts---document)

#### Model.findById
Please refer to [coll.findById](#collfindbyidid-fields-opts---document)

#### Model.findReadOnly
Please refer to [coll.findReadOnly](#collfindreadonlyqueryorid-fields-opts---documents)

#### Model.findOneReadOnly
Please refer to [coll.findOneReadOnly](#collfindonereadonlyqueryorid-fields-opts---document)

#### Model.findByIdReadOnly
Please refer to [coll.findByIdReadOnly](#collfindbyidreadonlyid-fields-opts---document)


#### The following API is removed
* findByIdAndRemove
* findByIdAndUpdate
* findOneAndUpdate
* findOneAndRemove

### Schema

#### Indexes

ensureIndex is NOT supported. 

Memdb does not store any index definition. Indexes are defined in options which pass to `memdb.startServer`. Please refer to [genCollectionConfig]().

Secondary indexes is NOT supported

##### indexIgnore
Exclude some common values from index. Values like '', -1 occurs too often, which can make the index too large.
Value 'null' or 'undefined' is ignored by default.
```js
name : {type : String, indexIgnore: ['', -1]};
```

#### Types
The following types are supported
* String
* Number
* Array
* Boolean
* Mixed

The following types are NOT supported
* Date
* Buffer
* ObjectId

### Queries
MemDB support only field-value pair in query, and the queried fields must be declared as index. If you want more complex query, please refer to [Access backend MongoDB]()

```js
Model.find({_id : 1}); //OK!
Model.find({name : 'rain', age : 30}); //OK only if 'name' and 'age' is declared as compound index
Model.find({age : {$gte : 30}}); //Error! not supported
```
 
### Access backend MongoDB
You can use mdbgoose to access backend MongoDB (instead of memdb), which is useful when you want complex and non-realtime queries. The data fetched directly from backend MongoDB is readonly, never write directly to backend MongoDB.

The API you can use is below, original mongoose API is renamed with 'Mongo' suffix
* mongoose.connect -> mongoose.connectMongo
* mongoose.disconnect -> mongoose.disconnectMongo
* Model.find -> Model.findMongo
* Model.findOne -> Model.findOneMongo
* Model.findById -> Model.findByIdMongo

## StandAlone Mode
Start memdb server in [Standalone mode](Guide#standalone-mode)
```
node app/server.js --shard=s1 --conf=./memdb.json
```

#### Command line arguments
* `--shard`(required) - shardId to start
* `--conf` - path. Specify config file path. If not specified, the following paths will be searched in order  [./memdb.json, ~/.memdb.json, /etc/memdb.json]
* `--daemon` - start as daemon
* `--help` - display help

#### memdb.json
```js
{
    // Global settings for all shards

    //log config
    "log" : {
        "path" : "/tmp",
        "level" : "DEBUG"
    },

    //promise config
    "promise" : {
        "longStackTraces" : true
    },

    //collections config
    "collections" : {
        "player" : {
            "indexes" : [
                {
                    "keys" : ["areaId"],
                    "unique" : false,
                    "valueIgnore" : {
                        "areaId" : ["", -1]
                    }
                },
                {
                    "keys" : ["deviceType", "deviceId"],
                    "unique" : true
                }
            ]
        }
    },

    // Shard specific config, will override global setting

    "shards" : {      
        "s1" : { // shardId
            "host" : "127.0.0.1", //server address
            "port" : 3000, // server port            
            "backend" : { // backend storage config
                "engine" : "mongodb",
                "url" : "mongodb://localhost/memdb-test",
                "options" : {}
            },            
            "locking" : { // locking redis config
                "host" : "127.0.0.1",
                "port" : 6379,
                "db" : 0
            },        
            "event" : { // event redis config
                "host" : "127.0.0.1",
                "port" : 6379,
                "db" : 1
            },            
            "slave" : { // slave redis config
                "host" : "127.0.0.1",
                "port" : 6379,
                "db" : 2               
            },

            "logger" : { // Override global setting
                "path" : "/tmp",
                "level" : "INFO"
            }
        },

        "s2" : {
            "host" : "127.0.0.1",
            "port" : 3001,
            "backend" : { // backend storage config
                "engine" : "mongodb",
                "url" : "mongodb://localhost/memdb-test",
                "options" : {}
            },            
            "locking" : { // locking redis config
                "host" : "127.0.0.1",
                "port" : 6379,
                "db" : 0
            },        
            "event" : { // event redis config
                "host" : "127.0.0.1",
                "port" : 6379,
                "db" : 1
            },            
            "slave" : { // slave redis config
                "host" : "127.0.0.1",
                "port" : 6379,
                "db" : 3               
            }
        }
    }
}
```

## Offline Scripts
Database maintenance scripts. You must __shutdown all shards before running offline scripts__

```js
var offlinescripts = require('memdb').offlinescripts;

yield offlinescripts.xxxx();
```

#### rebuildIndex(backendConf, collName, keys, opts)
Rebuild index data. To update index on a non-empty database, or fix corrupted index data.

* `backendConf` - backend config. The backend used in your memdb cluster.
* `collName` - collection name
* `keys` - index keys
* `opts` - index opts

```js
var backend = {engine : 'mongodb', url : 'mongodb://localhost/memdb-test'};
yield offlinescripts.rebuildIndex(backend, 'player', 'key1 key2', {unique : true});
```

#### dropIndex(backendConf, collName, keys)
Drop existing index data.

* `backendConf` - backend config. The backend used in your memdb cluster.
* `collName` - collection name
* `keys` - index keys

```js
var backend = {engine : 'mongodb', url : 'mongodb://localhost/memdb-test'};
yield offlinescripts.dropIndex(backend, 'player', 'areaId');
```
