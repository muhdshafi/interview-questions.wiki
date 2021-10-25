Wait for all threads to complete]
https://stackoverflow.com/questions/7939257/wait-until-all-threads-finish-their-work-in-java#:~:text=submit(Runnable)%20%2C%20submit(,invokeAll(...)
* **States**
    * New  - When a new thread is created, it is in the new state.
    * Runnable  - In this state, a thread might actually be running or it might be ready run at any instant of time.
    * Blocked/Waiting - Either blocked by I/O, or waiting to acquire lock on critical section already locked another thread.
    * Timed Waiting - A thread lies in this state until the timeout is completed or until a notification is received
    * Terminated - Executions completed
* sleep, wait, notify and notifyAll, volatile
    * sleep- current thread pause execution for the given time, lock is not released
    * wait - current thread move to the waiting state, release the lock
    * notify - notify one random thread among the threads waiting for the same resource
    * notifyAll - notify all the thread waiting for the same resource and let them compete each other to get the lock
    * volatile - volatile variables are always read from main memory unlike read from CPU level cache.
* Runnable vs Callable
    * Runnable Task can be run using Thread class or ExeuctorService, where as Callable task can be run using ExecutorService only.
    * Runnable doesn't accept any parameter nor return a any value
    * Callable doesn't accept any parameter but return generic value
* Custom Thread Pool Implementation  
???   




    * Runnable doesn't propagate any Checked Exception as it doesn't have throws keyword  with method.
    * Callable propagate checked exceptions, the result or Exception is wrapped in Future Object. 
