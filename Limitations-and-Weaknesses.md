We list the dark side of CPFS in this page.

## Limitations ##

Most filesystems have some hard architectural limitations here and
there.  These limitations allow us to write efficient code and do so
quickly.  We list what we know about here.  Note that you are likely
to hit performance wall before you hit the architectural limits listed
here.

  * Maximum number of MS: 2
  * Maximum number of DS groups: No architectural limit.
  * Maximum number of clients: Around 1M.
  * Maximum file size: as limited by FUSE, i.e., 2^64 - 1 bytes.
  * Maximum filesystem size: 2^64 - 1 bytes.
  * Maximum number of files: Limited by the filesystem storing the MS
    and DS data directories.  Around 3 files in the MS data directory
    is used per CPFS file; and around 2 files in the DS data directory
    of each data server of the allocated group is used.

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
    strong cryptography in the system.
  * *No support of IPv6 or RDMA networks*.  (Infiniband networks must
    use IPoIB to use CPFS, which incurs larger latency and overheads.)
  * *Filesystem quota is not supported*.
  * *Only client-local flock, provided by FUSE, is available*.  It is
    quite unlikely that we can make it fast and robust enough to be
    useful.
  * *Not very mature*.  We have only a few important deployments so
    far.  While they have run for multiple years, and some of them runs
    for many months without a single failure, we expect a few issues
    still hiding somewhere.

Given enough development time some of these issues can be fixed.
