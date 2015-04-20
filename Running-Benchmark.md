Once you execute the benchmark program, the corresponding DB module will be initialized with the configured number of documents, and you will see the messages below on the screen:

```
 === benchmark configuration ===
DB module: ForestDB
random seed: 984368688
filename: data/dummy# (initialize)
# documents (i.e. working set size): 1000000
# threads: reader 1, iterator 0 (max), writer 1 (max)
block cache size: 2.00 GB
WAL size: 4096
indexing: hb+trie
key length: Norm(32,2) / body length: Norm(512,2)
batch distribution: Zipfian (s=0.00, group: 8 documents)
benchmark duration: 60 seconds
read batch size: point Norm(5,1), range Norm(1000,100)
write batch size: Norm(16,2)
inside batch distribution: Uniform (-16 ~ +16, total 32)
write ratio: max capacity (synchronous)
compaction threshold: 50 % (period: 15 seconds, auto)

initialize
[1.5 s] 262144 / 1000000 (174536.82 ops, 163638.72 ops, 26.2 %, 172.00 KB)  (-4 s)
```

The benchmark program first prints the summary of configurations, and then shows the progress of the initial load. Each number represents the meanings below:

```
[elapsed time] # docs inserted / # total docs 
(inst. throughput, avg. throughput, percentage, amount of disk writes) 
(expected remaining time)
```

If you do not need initialization (i.e., initial load) but want to use the existing DB instance, execute the benchmark program with `-e` flag as follows:

`./fdb_bench -e`

After the DB is loaded, the benchmark starts to run. You can see the current status on the display during the benchmark:

```
(6.9 s / 60 s, 274928.68 ops, 289003.25 ops)
 [1]     [2]   [3]            [4]
(1.27 GB / 592.43 MB) (705.02 MB, 102.11 MB/s 6.0 x, 111.61 MB/s 4.5 x)
 [5]       [6]         [7]        [8]         [9]    [10]        [11]
```

where each number denotes:

* [1]: The elapsed time.
* [2]: The configured running time of the benchmark.
* [3]: The average throughput (ops/sec).
* [4]: The instant throughput for each 0.1 second (ops/sec).
* [5]: The current size of the DB file (only for ForestDB and Couchstore).
* [6]: The size of live data in the DB instance (only for ForestDB and Couchstore).
* [7]: The total amount of data actually written on disk
* [8]: The average disk write throughput
* [9]: The average write amplification
* [10]: The instant disk write throughput
* [11]: The instant write amplification

You can force the benchmark to quit by pressing `Ctrl+C`. The benchmark program will not exit immediately, but wait for the normal termination of the corresponding DB module, to avoid data loss or corruption. If you still want to stop the benchmark program, press `Ctrl+C` again. A confirm message below will occur, then type `y`. 

```
waiting for termination of DB module..
^C
Are you sure to terminate (y/N)? y
Force benchmark program to terminate.. (data loss may occur)
```

After the benchmark terminates, you can see the brief results as follows:
```
60.0 sec elapsed
13660281 reads (227522.61 ops/sec, 4.40 us/read)
1695693 writes (28243.09 ops/sec, 35.41 us/write)
total 15355974 operations (255765.70 ops/sec) performed
[proc IO] 7225671680 bytes written (6.73 GB)
total 6604341248 bytes (6.15 GB) written during benchmark
average disk write throughput: 104.90 MB/s
3.80 KB written per doc update (7.2 x write amplification)
```

Note that both the total amount of disk writes and write amplification are displayed only on Linux platform, as it gathers the source data from Proc file system. 

Benchmark program finally displays the distribution of read/write operation latency. It presents average latency and five selected (1st, 5th, 50th, 95th, and 99th) percentile latencies for both read and write operations. 
```
write latency distribution
22097 samples (1000 Hz), average: 215.52 us
181 us (1%), 185 us (5%), 213 us (50%), 264 us (95%), 534 us (99%)

read latency distribution
59399 samples (1000 Hz), average: 19.48 us
9 us (1%), 12 us (5%), 19 us (50%), 29 us (95%), 37 us (99%)
```

