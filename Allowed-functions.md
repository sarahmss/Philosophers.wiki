## Functions
| Allowed functions   |  Definition   |
| ------------------- | ------------------- |
| usleep              | suspend execution for microsecond intervals |
| gettimeofday        | can get the time as well as a timezone. |
| pthread_create      | create a new thread |
| pthread_detach      | marks the thread identified by thread as detached. When a detached thread terminates, its resources are automatically released back to the system without the need for another thread to join with the terminated thread. |
| pthread_join        | join with a terminated thread |
| pthread_mutex_init  | Initialize a mutex |
| pthread_mutex_destroy| destroy a mutex |
| pthread_mutex_lock   | lock a mutex | 
| pthread_mutex_unlock | unlocke a mutex |
a mutex (mutual exclusion object) is a program object that is created so that multiple program thread can take turns sharing the same resource, such as access to a file.
![image](https://user-images.githubusercontent.com/62228465/150819553-be58c36b-39f3-4c1a-925f-3dc7dd7cd62e.png)
