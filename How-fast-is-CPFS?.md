We do not frequently test the speed of the system, because the
resources required for doing so is not trivial.  The last time we did
it is at the end of 2016.  The code is very close to what we have now,
but at that time we didn't have the Dockerfiles to compile binaries
for many platforms.  The test is done in CentOS 7, although the code
is compiled on CentOS 6.  If we do it again now the figures is likely
to be slightly better.

## Test system ##

  * 7 servers used in the test.
  * Servers have E5-2680 CPU, running at 2.5 GHz.
  * Storage used are XFS over SSD disks, with I/O throughput of 450
    MB/s for read and 360 MB/s for write.
  * Interconnect is Mellanox Infiniband MT27500 via IPoIB, around
    10GB/s bandwidth visible at each node.

## Tests performed ##

  * We build a CPFS cluster of 1 DSG, with each server serving as
    either an MS or a DS.
  * The servers double as clients in the tests: each server runs one
    instance of the CPFS client.  MS are first used, before DS.
  * We tested single thread performance with dd, and cluster
    performance with iozone.  In both cases, sequential read writes
    are performed.

## Summary results ##

Single thread performance.

  * The tests write 32GB of data, read it back and write it with
    different content, using dd.
  * Single thread performance is mostly bound by the CPU usage of the
    FC: In essentially all tests a CPFS client thread is using nearly
    100% CPU time.  The performance is higher when blocks are of the
    larger size 1 MiB, and lower when blocks are of the smaller size
    32 kiB, the difference is supposed to be FUSE overheads.
  * The actual numbers (rewrite won't use cache):

                       Write     Read      Rewrite
        1 MiB blocks   650 MB/s  480 MB/s  520 MB/s
        32 kiB blocks  500 MB/s  450 MB/s  400 MB/s

Throughput tests.

  * The tests write 16GB of data in each client, rewrite it, read it
    back and re-read it, using iozone.
  * Throughput test performance with at least 2 threads is mostly
    bound by the disk I/O throughput.  It is part of the reason why we
    think it important to set up the system to start writing sooner.
  * The actual numbers (MB of throughput, rewrite and reread allowed
    to use cache):

        [N] Trial Write Rewrite Read Reread
         1    1    649    770    513   825
         1    2    707    755    489   715
         2    1   1294   1167    938  2626
         2    2   1231   1304    932  2745
         3    1    894    836   1384  3129
         3    2    898    853   1436  3698
         4    1    954    712   1740 10316
         4    2    891    762   1643  6379
         5    1    893    735   2138 15814
         5    2    859    722   2027 12704
         6    1    868    722   2248 15806
         6    2    840    730   2138 10797
         7    1    670    700   1919 23245
         7    2    689    710   1845 18385

  * The theoretical maximum throughput considering only disk I/O
    throughput can be calculated to be around 1.4 GB/s for write and
    960 MB/s for rewrite.
  * When we use the two MS to access the system, most of that maximum
    write throughput is achieved.
  * When we use the DS to serve as clients as well, the performance
    drops to 900 MB/s and 750 MB/s for write and rewrite respectively.
    Exact reason is uncertain, but it may be due to the network
    latency introduced by using DS as FC as well.
  * Theoretical read throughput is around 2.2 GB/s given the disk I/O
    throughput.  It is achieved when we use 5 threads (DS are
    employed).
  * As said before, using DS as FC causes degradation of write
    performance, perhaps due to network latency introduced to the
    checksum mechanism.  Read performance seems unaffected, though.

## Note ##

CPFS uses a rather loose idea of `fsync()`.  The call is supposed to
write all modified in-memory data of the file to the disk.  In CPFS,
we mean "wait until all data written before the `fsync()` call are
replied by the servers."  In other words, we just ensure that the data
hits the network servers, rather than that it hits the disks of the
servers.  We believe that this is all that it really necessary in most
cases, due the the fault-tolerant nature of CPFS.
