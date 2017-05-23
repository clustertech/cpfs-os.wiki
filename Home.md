Welcome to the wiki of CPFS!

CPFS is a parallel filesystem for Linux written by
[ClusterTech](http://www.clustertech.com/).
We aggregate disk space in stock 64-bit servers,
and provide file system service through the FUSE interface.
We want to know what performance we can achieve
for a space conserving filesystem that is fault tolerant,
easy to install and with server data which can easily be understood.

Follow the
[README.md](https://github.com/clustertech/cpfs-os/blob/master/README.md)
document to learn what it is, how to install it to your system, how to
build the code yourselves, and how to modify it.
You can also see some performance figures
[here](How-fast-is-CPFS%3F).

## Features ##

### Scalable ###

The CPFS architecture includes two meta-data servers with any number
of data server groups, each containing 5 data servers (or another
number you choose to recompile the server for).  This allows your data
to be expanded arbitrarily.

### Built in fault tolerance ###

CPFS uses multiple servers to provide redundancy, tolerating the loss
of one MS and one DS per DS group.  If more than that failed, the
system needs can be shutdown and restarted if that number of server
can be recovered.  Failover is immediate upon server failure.  Upon
server recovery, data resynchronizes with the other servers
automatically.

### Space conserving ###

Data are stored similar to RAID-5 disk arrays.  The amount of space
for data redundancy is only 25%.  While GlusterFS has a comparible
mode of operation (called dispersed volumes), it is quite a bit slower
than CPFS (our test shows CPFS has around twice the speed).

### POSIX-compliant filesystem ###

A FUSE (Filesystem in USErspace) based Linux client provides a view of
the filesystem to applications.  The client supports most filesystem
operations, including the use of extended user attributes.
Applications see a single tree of files with full metadata consistency
and close-to-open data consistency.  This means most applications can
run unmodified on CPFS.

### Locally cached ###

Unlike most parallel filesystems, we allow clients to cache the
metadata and data received, and invalidate clients as they are
modified.  This allows our system to perform well for applications
which repeatedly read some of the filesystem data, while maintaining
a good cache coherency model.

### Well tested ###

Various workloads are used to test the system, both for running
different benchmarks, filesystem test suites, and applications, and
for repeated failures and resync of servers.  All unexpected errors
found are treated seriously.  CPFS is also used to run one of our
mission-critical operation in ClusterTech, giving us many chances to
fix problems.

### Support two permission models ###

The use of FUSE has a number of caveats.  We allow system admins to
choose among two permission models, either to check access in the
metadata server or in the clients.  The former allows ACLs to work,
while the latter makes the semantics of supplementary user groups more
intuitive.

### Prebuilt for many distributions ###

CPFS is prebuilt for CentOS, Fedora, Ubuntu, and Debian, allowing
deployment without manual building.  All of the resulting packages are
tested to ensure that they can at least bring up a working cluster and
have the filesystem mounted.

## Other benefits ##

### Run fully in user space ###

No need to match kernel versions or install kernel modules.  All that
required is a Linux kernel supporting FUSE, which is a standard
component of the kernel for a long time.

### Easy to understand ###

CPFS is a simple filesystem, and the codebase is quite easy to follow.
It is also fully documented, further reducing the efforts required to
tweak the system.

CPFS is easy to understand in another aspect: the internal files used
to represent the filesystem is laid out in a way which is very
assessible.  You will see files in the data directory representing
dentries and inodes, and their attributes mirroring the attributes
in the filesystem as visible by the clients.

### Easy to build ###

CPFS is built with docker.  To build CPFS, you just need to slightly
modify a Dockerfile and run `docker build` for it.  The CPFS code only
have dependencies on a few libraries (FUSE, Boost, Botan, Pantheios),
and the Docker file handles their installation and packaging.  Upon
completion your package is ready for your distribution of choice.

## Weaknesses ##

Being a simple filesystem, we have lots of weaknesses.

  * *Inflexible server architecture*.  There can only be two metadata
    servers.  The filesystem can grow only by DS groups, normally 5
    data servers at a time.  It can only grow, not shrink; it cannot
    rebalance.  On the other hand, it is different to be able to
    rebalance in code and to be able to rebalance in practice: large
    filesystems typically make it impractical to rebalance anyway,
    even if filesystem code supports it.
  * *Inflexible redundancy provision*.  We always use a scheme similar
    to RAID-5 for data redundancy, and simple replication for metadata
    redundancy.  We believe that this is reasonable choice for a wide
    range of applications.  But if you need a more robust system than
    this, you have to look elsewhere.
  * *Protect against node failures, not link failures*.  The system
    assumes that a failure means a node cannot communicate with all
    other nodes.  If a node can communicate with some nodes but not
    all, the system will likely misbehave.  This has implications when
    deciding on the architecture of the system.  For example, it means
    it is best to have a switch connecting all the servers, so that
    the assumption is valid.
  * *Stop-the-world resynchronization*.  Upon server recovery, a
    resynchronization is triggered.  During the process, there is no
    response to filesystem requests.  This is not a problem if the
    resynchronization is quick, i.e., the combined size of modified
    files is not large.  This is a big problem if this is not the
    case.  We are currently looking into ways to make the problem less
    severe.
  * *Userspace overheads*.  Because we use FUSE, the number of context
    switches needed is doubled.  The server also runs in userspace.
    These mean CPFS cannot compete against in-kernel filesystems like
    Lustre in performance.  It is the price to pay for being easy to
    write and install.  We tried to be as efficient as we can given
    these limits.
  * *High-level filesystem representation overheads*.  To create a
    filesystem with easy-to-understand internal structure and to
    reduce development costs, we reuse the filesystem semantics of the
    filesystems of the metadata servers.  That means performance is
    dependent on many factors like filesystem caching, which makes
    performance less predictable.
  * *No protection against eavesdropping, and limited protection
    against attacks*.  Our main focus is a filesystem for use in
    private networks.  To maintain efficiency, we give up the use of
    strong cryptograph in the system.
  * *No support of IPv6 or RDMA networks*.  (Infiniband networks must
    use IPoIB to use CPFS, which incurs larger latency and overheads.)
  * *Filesystem quota is not supported*.
  * *Only client-local flock, provided by FUSE, is available*.  It is
    quite unlikely that we can make it fast and robust enough to be
    useful.
  * *Not very mature*.  We have only a few important deployments so
    far.  While they have run for multple years, and some of them runs
    for many months without a single failure, we expect a few issues
    still hiding somewhere.

Given enough development time some of these issues can be fixed.

## Comments ##

We love to hear your comments!  You can contact us by sending E-mail
to cpfs@clustertech.com.
