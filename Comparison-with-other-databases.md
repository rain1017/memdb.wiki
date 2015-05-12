Database | Performance      | Horizontally Scalable | Transaction Support | Data Structure  | High Availability
---------|------------------|-----------------------|---------------------|-----------------|------------------
MySQL    | Medium (Disk I/O)| No                  | Yes (with InnoDB)   | Row based       | Yes
MongoDB  | Medium (Disk I/O)| Yes                 | No (except some basic atomic modifier) | Object (BSON)   | Yes
Redis    | High (In Memory) | Yes                 | No (.multi can do some 'transaction like' thing) | Very Elemental  | Yes
MemDB    | High (In Memory) | Yes                 | Yes                 | Object (JSON)   | Yes