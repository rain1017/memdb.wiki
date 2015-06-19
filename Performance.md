## Performance optimize guide

Access the same data from the same shard if possible.
If there is any indexed fields, access docs that has same index value from the same shard.

In production environment, make sure
* Set log level to WARN
* Disable promise longStackTraces
* Turn off lineDebug in log4js.json


## Performance metrics

The following data is tested on AWS c4.2xlarge(Intel Xeon 2.9G), Ubuntu 14.04, Node v0.12.04

Test item   | Rate
----------- | -----------
operations (1 shard) | 20,000/s
transactions(with 1op) (1 shard) | 5,200/s
transactions(with 10op) (1 shard) | 1,400/s
operations with index (1 shard) | 17,000/s
transactions(with 1op) (2 shards random route) | 2,100/s
