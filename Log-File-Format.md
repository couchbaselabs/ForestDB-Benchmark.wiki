ForestDB-Benchmark program records the benchmark status into a log file for each benchmark run. A log file contains all messages that were displayed on the screen, and also keeps track of instant status for every 0.1 second. 

The following is an example of instant status records in a log file:
```
0.1 147586.69 147605.86 11956 2813
0.2 142232.57 136893.34 24360 4106
0.3 151341.43 169576.73 39726 5707
0.4 158348.74 179387.52 55159 8228
0.5 153835.55 135795.81 68387 8588
0.6 159731.80 189232.68 84582 11328
0.7 157556.04 144520.40 98035 12336
0.8 160843.07 183872.32 114756 14014
0.9 164171.12 190815.97 131417 16447
1.0 162397.34 146447.74 145799 16719
1.1 165683.91 198568.94 163302 19086
1.2 165494.35 163430.50 178185 20557
1.3 167246.62 188293.26 195460 22123
1.4 169798.00 202987.91 213227 24669
1.5 168735.22 153871.52 228138 25155
```

where each column means:

* The elapsed time (seconds).
* The average throughput (ops/sec)
* The instant throughput (ops/sec)
* The number of read operations that successfully performed.
* The number of write operations that successfully performed.
