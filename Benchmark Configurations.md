All options for running ForestDB-Benchmark are configured in `bench_config.ini` file that should exist in the same directory to the benchmark executable file.

Same as ordinary INI files, it consists of several **sections** that also consist of several **property-value** pairs.

The example below is the default configuration setting:

```INI
[document]
ndocs = 1000000

[log]
filename = logs/ops_log

[db_config]
cache_size_MB = 2048
compaction_mode = auto
wbs_init_MB = 256
wbs_bench_MB = 4
fdb_wal = 4096
wt_type = b-tree

[db_file]
filename = data/dummy
nfiles = 1

[population]
nthreads = 8
batchsize = 4096

[key_length]
distribution = normal
median = 32
standard_deviation = 2

[threads]
readers = 1
writers = 1
reader_ops = 0
writer_ops = 0

[prefix]
level = 0
nprefixes = 100
distribution = uniform
lower_bound = 4
upper_bound = 12

[body_length]
distribution = normal
median = 512
standard_deviation = 32

[operation]
#nbatches = 1500000
duration = 60
#nops = 4000000

batch_distribution = zipfian
batch_parameter1 = 0.0
batch_parameter2 = 8

batchsize_distribution = normal

read_batchsize_median = 5
read_batchsize_standard_deviation = 1
read_query = id

write_batchsize_median = 16
write_batchsize_standard_deviation = 2

#operation_distribution = uniform
batch_range = 65536

write_ratio_percent = 1000
write_type = sync

[compaction]
threshold = 50
```

#### `[document]` 
* `ndocs`: The total number of documents (i.e., the working set size).

#### `[log]` 
* `filename`: The prefix of the path names of log files. The 32-bit Unix time value and `.txt` extension will be appended at the actual log file name (e.g. `ops_log_1412565169.txt`).

#### `[db_config]` 
This section contains DB module-specific configurations.

* `cache_size_MB`: The size of buffer cache that each DB module manages by itself, in the unit of MiB. Note that Couchstore does not have its own cache so that this property will be ignored in `couch_bench`.

* `compaction_mode`: Select the compaction mode of ForestDB.
	* `compaction_mode = auto`: ForestDB will enable auto-compaction daemon.
	* `compaction_mode = manual`: The auto-compaction daemon in ForestDB is disabled, but the benchmark program will periodically invokes compaction.

* `wbs_init_MB`: The size of write buffer for LevelDB and RocksDB in the unit of MiB, during the initial bulk load.

* `wbs_bench_MB`: The size of write buffer for LevelDB and RocksDB in the unit of MiB, during the benchmark.

* `fdb_wal`: The size of WAL in ForestDB, in the unit of the number of documents.

* `wt_type`: The type of indexing scheme in WiredTiger. ***(experimental)***
	* `wt_type = b-tree`: Use B+tree-based indexing.
	* `wt_type = lsm-tree`: Use LSM-tree-based indexing.

#### `[db_file]` 

* `filename`: The prefix of the path names of DB instances.

* `nfiles`: The number of DB instances that will be concurrently accessed and modified. Suppose that there are *m* DB instances, *n* documents are evenly divided and inserted into each DB instance. As a result, each DB instance will accommodate *n/m* documents.
	* LevelDB and RocksDB open at least 1,000 files simultaneously per instance, thus you need to enlarge the maximum file open limit as follows:
	`ulimit -n [max_file_open_value]`
	

#### `[population]` 

* `nthreads`: The number of concurrent threads that populate each DB instance during the initial load. If this value is larger than the number of DB instances (i.e., `[db_file]:nfiles`), it is automatically re-adjusted to `nfiles`.

* `batchsize`: The write batch size during the initial load.

#### `[key_length]` 

#### `[threads]` 

#### `[prefix]` 

#### `[body_length]`

#### `[operation]`

#### `[compaction]`
