Once you execute the benchmark program, the corresponding DB module will be initialized with the configured number of documents, and you will see the messages below on the display:

```
 === benchmark configuration ===
DB module: ForestDB
random seed: 1131157577
filename: data/dummy# (initialize)
# documents (i.e. working set size): 1000000
# threads: reader 1 (max), writer 1 (max)
block cache size: 2.00 GB
WAL size: 4096
key length: Norm(32,2) / body length: Norm(512,32)
batch distribution: Zipfian (s=0.00, group: 8 documents)
benchmark duration: 60 seconds
read batch size: Norm(5,1) / write batch size: Norm(16,2)
inside batch distribution: Uniform (-65536 ~ +65536, total 131072)
write ratio: max capacity (synchronous)
compaction threshold: 50 % (auto)

initialize
[2.0 s] 315392 / 1000000 (31 %) (-4 s)
```

The benchmark program first prints the summary of configurations, and then shows the progress of the initial load. Each number represents the meanings below:

`[elapsed time] # docs inserted / # total docs (percentage) (expected remaining time)`

If you do not need initialization but want to use the existing DB instance, execute the benchmark program with `--e` flag as follows:

`./fdb_bench --e`

After the DB is loaded, the benchmark starts to run. You can see the current status on the display during the benchmark:

```
(21.8 s / 60 s, 204370.09 ops, 206255.93 ops) (626.25 MB / 594.76 MB)
 [1]      [2]   [3]            [4]             [5]         [6]
```

where each number means:

* [1]: The elapsed time.
* [2]: The configured running time of the benchmark.
* [3]: The average throughput (ops/sec).
* [4]: The instant throughput for each 0.1 second (ops/sec).
* [5]: The current size of the DB file (only for ForestDB and Couchstore).
* [6]: The size of live data in the DB instance (only for ForestDB and Couchstore).

You can force to quit the program using Ctrl+C. The benchmark program will not exit immediately, but wait for the normal termination of the corresponding DB module, to avoid data loss or corruption. If you still want to stop the benchmark program, press Ctrl+C again. A confirm message below will occur, then type `y`. 

```
waiting for termination of DB module..
^C
Are you sure to terminate (y/N)? y
Force benchmark program to terminate.. (data loss may occur)
```

After the benchmark terminates, you can see the brief results as follows:
```
60.0 sec elapsed
10448505 reads (174127.92 ops/sec)
670315 writes (11171.03 ops/sec)
total 11118820 operations (185298.95 ops/sec) performed
[proc IO] 3950505984 bytes written (3.68 GB)
total 3327479808 bytes (3.10 GB) written during benchmark
average disk write throughput: 52.88 MB/s
4.85 KB written per doc update (9.7x write amplification)
```

Note that the total amount of disk writes and the write amplification are displayed only on Linux platform, because it gathers the data from Proc file system. 
