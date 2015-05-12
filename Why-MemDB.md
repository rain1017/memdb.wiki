* __Performance__ : Data access is mainly based on in process memory, which is extremely fast.

* __Scalable__ : System is horizontally scalable by adding more shards.

* __Transaction__ : Full transaction support like traditional database, data consistency is guaranteed. 'row' based locking mechanism is used.

* __High Availability__ : Each shard is backed by one or more redis replica, you will never lose any commited data.
