- [x] __Performance__ : Data access is mainly based on in process memory, which is extremely fast.

- [x] __Scalable__ : System is horizontally scalable by adding more shards.

- [x] __Transaction__ : Full transaction support like traditional database, data consistency is guaranteed. 'row' based locking mechanism is used.

- [x] __High Availability__ : Each shard is backed by one or more redis replica, you will never lose any commited data.

__Comparison with other databases__

Database | Performance      | Horizontally Scalable | Transaction Support | Data Structure  | High Availability
---------|------------------|-----------------------|---------------------|-----------------|------------------
MySQL    | Medium (Disk I/O)| No                    | Yes (with InnoDB)   | Row based       | Yes
MongoDB  | Medium (Disk I/O)| Yes                   | No (except some basic atomic modifier) | Object (BSON)   | Yes
Redis    | High (In Memory) | Yes                   | No (.multi can do some 'transaction like' thing) | Very Elemental  | Yes
MemDB    | High (In Memory) | Yes                   | Yes                 | Object (JSON)   | Yes