Accumulating factory built as set of chained factory nodes
Each node responsible for executing of the very small piece of work
At the moment I have such stuff to be done:
    - external requests handling
    - version stabilization
    - snapshot accumulation
    - synchronization of the data that is not available locally
    - runtime failover protection

Node types:
* FrontEndNode - sort of service layer which handle incoming
  requests and behave as accumulating factory external endpoint.
  No validation or calculation is done and shouldn't be done on this 
  layer (and even other layers)

* VersionPublisherNode - handle incoming unconfirmed version changes 
  and publish own state updates

* SnapshotAccumulatorNode - accumulate snapshot latest state, gives
  super fast search by snapshot version number

* LocalTransactionStoreNode - local transaction log storage. Each instance
  of IAccumulatingFactory should keep local transaction log until it has been
  successfully uploaded to the SharedStoreNode

* SharedStoreNode - shared storage (DB) that keeps latest snapshot of each
  factory object. The slowest part of the accumulating factory