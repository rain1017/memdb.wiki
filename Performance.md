## Performance optimize guide

Access the same data from the same shard if possible

In production environment, make sure
* Set log level to WARN
* Disable promise longStackTraces
* Turn off lineDebug in log4js.json


## Performance metrics

The following data is tested on AWS c4.2xlarge(Intel Xeon 2.9G), Ubuntu 14.04, Node v0.12.04

Test item   | Rate
----------- | -----------
Transaction (1 shard) | 2600/s
In transaction query (1 shard) | 7200/s
Transaction (2 shards) | 2800/s (bottleneck is client)
Transaction (2 shards random route) | 1800/s
Transaction with index (1 shard) | 1300/s
