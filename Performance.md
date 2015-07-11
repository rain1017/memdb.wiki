## Performance metrics

The following data is tested on AWS c4.2xlarge(Intel Xeon 2.9G), Ubuntu 14.04, Node v0.12.04

Test item   | Rate
----------- | -----------
operations (1 shard) | 25,000/s
transactions(with 1op) (1 shard) | 7,500/s
transactions(with 10op) (1 shard) | 1,900/s
operations with index (1 shard) | 21,000/s
transactions(with 1op) (2 shards random route) | 3,900/s
