Some thoughts:

- Avoid situations where your combination of core size and queue size forces every request to wait in queue:  If `CoreSize < RunRate < (CoreSize + QueueSize)` then we will NEVER increase our pool size beyond core and we will ALWAYS send messages to the queue to wait, even though we have the capacity to process them.
- Avoid generating threads that will wait on some other constrained resource like DB connections.  If you have 100 threads but only 25 DB connections, you won't be running 100 tasks in parallel, but 25 at a time.
- Avoid setting thread pool sizes larger than the app can actually process.  If 300 threads are going to push you over your memory limits and kill the pod, it's better to set your pool sizes lower and handle the `RejectedExecutorException` at runtime.