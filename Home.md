# Workflow, scenario and problems

### Scenario: 
  * **n** philosophers, **n** forks.
  * **n >= 1**
  * The philosophers alternatively eat, think, or sleep. any action can be done simultaneously.
  * A philosopher needs both fork on his left and his right hand to eat, else, he can't.
  * every philosopher needs to eat and should never starve
![42Projects - Philosophers](https://user-images.githubusercontent.com/62228465/156863922-0a763454-d043-4023-9ed0-eb61806fa8bb.jpeg)



### Problems:
  * Deadlock: each of the pick up a fork, no one can eat, hence, a deadlock.
  * Starvation: if a philosopher is not able to eat for a long period of time, the said philosopher may die of starvation.


### you have two options of how to cleanly exit the program:
1) pthread_join() each of them; it works like waitpid() and frees the memory allocated to the thread; this way your main() exits only after each thread has finished working
2) pthread_detach() each of them; this way you can easily exit the main before each thread has finished working (you should still ensure that each of them exits at some point) and they'll quit automatically
notice that if you neither detach nor join and exit main(), the program may fall into a deadlock
also be aware that pthread_detach() requires tenderness with memory; it you've passed memory from the stack, not on the heap, and main() has exited (meaning the scope of the variables from the stack is left so they get destroyed and freed), then the threads will segfault

### Usefull links
* [Nice explanation](https://bestofcpp.com/repo/lavrenovamaria-42-philosophers)
* [Philosophers problem](https://pages.mtu.edu/~shene/NSF-3/e-Book/MUTEX/TM-example-philos-1.html)
* [philosophers-VM](https://www.notion.so/philosophers-VM-c60be9c836084edfbcd9c07e29b429c4)