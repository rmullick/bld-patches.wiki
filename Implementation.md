**BLD** mainly does the following two steps:

    a) load tracking,
    b) ordering run-queues

_a) load tracking_: To track load we need to hook at _activate_task()_ and _deactivate_task()_. At this particular point load tracking is done, which simply calculates the current rq's load and updates it accordingly. Run-queue loads are found by simply calling _weighted_cpuload()_. While trying to keep balance at task wakeup, simply calculating _weighted_cpuload()_ isn't enough and needs to accumulate sleeping tasks into account.

_b) ordering runqueues_: Ordering run-queues are simple and done by linking run-queues based on load from lowest to highest. Ordering run-queues are done after a run-queue load has been updated and makes necessary comparison with loaded run-queues to make it ordered. This ordering operations doesn't depend on number of run-queues i.e CPUs and it's a constant time operation.

 Run-queues are kept on a doubly linked list based on load we get from _weighted_cpuload()_, which makes easier to access less busiest queue and highest busiest queue. Maintaining run-queues with linked list are feasible for keeping it in order and maintaining large no of run-queues. This linked list's operations are protected with a single read-write spinlock.