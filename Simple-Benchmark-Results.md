We share the simple benchmark results using the [default configurations](https://github.com/couchbaselabs/ForestDB-Benchmark/blob/master/bench_config.ini). 

(Last updated Oct 8, 2014)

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

	* Since the OS and other programs are running and accessing the same disk concurrently, random I/O on this disk is extremely slow (~30 IOPS).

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

![oshdd_reader](https://cloud.githubusercontent.com/assets/5001031/4558537/963fe7ea-4ee1-11e4-8041-676bff5039c5.png)

![oshdd_writer](https://cloud.githubusercontent.com/assets/5001031/4558538/964022d2-4ee1-11e4-8477-3b524d2b0712.png)

![oshdd_wamp](https://cloud.githubusercontent.com/assets/5001031/4558535/963d6a56-4ee1-11e4-94c6-8b16d864b1f9.png)


### Physically separate HDD

![hdd_reader](https://cloud.githubusercontent.com/assets/5001031/4558541/9665f2a0-4ee1-11e4-98b0-1190bf380ba3.png)

![hdd_writer](https://cloud.githubusercontent.com/assets/5001031/4558543/967027ca-4ee1-11e4-991d-87e4740d602d.png)

![hdd_wamp](https://cloud.githubusercontent.com/assets/5001031/4558542/9668bde6-4ee1-11e4-9c1d-73fb656a3672.png)


### SSD

![ssd_reader](https://cloud.githubusercontent.com/assets/5001031/4558536/963e772a-4ee1-11e4-8140-81c905621e5b.png)

![ssd_writer](https://cloud.githubusercontent.com/assets/5001031/4558539/964a8b00-4ee1-11e4-82b6-84c5b69671ae.png)

![ssd_wamp](https://cloud.githubusercontent.com/assets/5001031/4558540/964d40de-4ee1-11e4-85c8-eb896cfad439.png)


