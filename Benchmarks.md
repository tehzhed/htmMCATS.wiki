#Introduction#

This repository provides a benchmark for different approaches studied in literature that aim at tuning the concurrency level of the application in order to maximize the throughput (commits / interval).

#Design choices#

For this benchmark, _intruder_ and _yada_ from the _STAMP_ suite have been chosen as the reference programs to try the approaches on.

Thread count will range from 2 to 8 threads and code will be executed on an Intel Processor-equipped machine with TSX extensions, making use of its HTM capabilities.

The length of an interval, i.e. the amount of time after which tuning is performed over the collected statistics, is, as suggested by some literature, 50ms.

_LOCK_ONLY_ approach is the approach which uses no optimization in concurrent thread execution based on collected throughput.

#Benchmarks#

##LOCK_ONLY##

###Commits###

###Aborts###

###Concurrency Window###

###Transactions with Locks###

##F2C2##

###Commits###

###Aborts###

###Concurrency Window###

###Transactions with Locks###

##PROBE##

###Commits###

###Aborts###

###Concurrency Window###

###Transactions with Locks###

##THROTTLE##

###Commits###

###Aborts###

###Concurrency Window###

###Transactions with Locks###
