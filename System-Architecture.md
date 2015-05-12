![architecture](https://github.com/rain1017/memdb/tree/master/doc/images/architecture.png)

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

Currently MongoDB is recommended for backend engine.

### Global Locking/Event (Redis)

Internal use for global locking/event mechanism, based on Redis.

### Shard Replica

Each shard use one Redis as data replication, you can add more replication to Redis too. 

All commited data can be restored after shard failure.

### Frontend Server

Frontend server is not a part of MemDB, it must be implemented properly.
 
Frontend server connect directly to user client side, it can be a nginx server, or connectors of game server, whatever. The job of frontend server is to do load balancing and routing. Remember, MemDB maximize performance when you __always access the same data from the same shard__, so the goal of routing algorithm is to make sure (if possible) the API accessing the same data is always being routed to the same backend server (In a typical game server scenario, using areaId as routing key is a good option).