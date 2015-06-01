## Performance optimize guide

Access the same data from the same shard if possible


In production environment, make sure

* Set log level to WARN
* Disable promise longStackTraces
* Turn off lineDebug in log4js.json


## Performance metrics

The following data is tested on Intel Xeon 2.9G, Ubuntu 14.04, Node v0.12.04, using in-process mode

Test item   | Rate
----------- | -----------
Transaction (one shard) | 1800/s
In transaction query (one shard) | 13000/s
Across shard query to same document | 400/s