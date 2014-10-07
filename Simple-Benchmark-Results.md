We share the simple benchmark results using the [default configurations](https://github.com/couchbaselabs/ForestDB-Benchmark/blob/master/bench_config.ini). 

Environment
--------
* CPU: Intel(R) Core(TM) i7-3770 CPU @ 3.40GHz

	* L1 cache: 256 KB

	* L2 cache: 1.0 MB

	* L3 cache: 8.0 MB

* RAM: 32 GB (DDR3, 1600 MHz)

* OS: Ubuntu 12.04.5 LTS (Linux version 3.8.0-29-generic)

* File system: Ext4

Since the entire working set is fitted into the RAM, the performance of reader threads will be much better than that of writer threads. This is because the entire DB files are maintained in OS's page cache so that no disk I/O is triggered during read operations.

If you wonder about the evaluation results under Disk Greater than Memory (DGM) situation, please refer to [Performance Results](https://github.com/couchbaselabs/forestdb/wiki/Performance-Results) page.


Disks 
-----
We used three different disks for the benchmark evaluations.

* OS-installed HDD: Western Digital Blue 400 GB (*WD4000AAKS-00TMA0*)

	* Since the OS and other programs are running and accessing the same disk concurrently, random I/O on this disk is extremely slow.

```
Timing cached reads:   29852 MB in  2.00 seconds = 14943.01 MB/sec
Timing buffered disk reads: 224 MB in  3.02 seconds =  74.24 MB/sec
```

* Physically separate HDD: Seagate Barracuda 1TB (*ST1000DM003-1CH162*)

```
Timing cached reads:   30202 MB in  2.00 seconds = 15118.88 MB/sec
Timing buffered disk reads: 538 MB in  3.00 seconds = 179.08 MB/sec
```

* SSD: Samsung 840 Evo 120 GB

```
Timing cached reads:   29898 MB in  2.00 seconds = 14966.82 MB/sec
Timing buffered disk reads: 484 MB in  3.01 seconds = 161.05 MB/sec
```


Results
-----

### OS-installed HDD

![oshdd_reader](https://cloud.githubusercontent.com/assets/5001031/4524475/d9f2471a-4d44-11e4-96cd-9103f1460ac3.png)

![oshdd_writer](https://cloud.githubusercontent.com/assets/5001031/4524476/d9f5852e-4d44-11e4-90d9-0b91f8688376.png)

![oshdd_wamp](https://cloud.githubusercontent.com/assets/5001031/4524472/d9ed4292-4d44-11e4-82d5-99ea94e0f01a.png)

### Physically separate HDD

![hdd_reader](https://cloud.githubusercontent.com/assets/5001031/4524474/d9f0866e-4d44-11e4-80c6-7e0002a2843d.png)

![hdd_writer](https://cloud.githubusercontent.com/assets/5001031/4524473/d9ef212a-4d44-11e4-9f03-40ffc1823734.png)

![hdd_wamp](https://cloud.githubusercontent.com/assets/5001031/4524471/d9e94b06-4d44-11e4-8bf7-490156ee8202.png)

### SSD

![ssd_reader](https://cloud.githubusercontent.com/assets/5001031/4524478/da14fecc-4d44-11e4-854f-b7c32e90094d.png)

![ssd_writer](https://cloud.githubusercontent.com/assets/5001031/4524480/da1ca622-4d44-11e4-8981-f19c62b0cfc0.png)

![ssd_wamp](https://cloud.githubusercontent.com/assets/5001031/4524479/da1abab0-4d44-11e4-8e3d-74f06db2bd6c.png)

