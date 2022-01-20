# [What is a Thread?](https://www.cs.miami.edu/home/visser/Courses/CSC322-09S/Content/UNIXProgramming/UNIXThreads.shtml)
The major difference between Process and Thread is a program under execution is known as a process. Thread is the smallest unit of a process which takes fewer resources than a process. they can share memory space in a process, while a processes runs in separate memory spaces.
* Thread or lightweight process is a basic unit of CPU utilization, it consists of:
    1. Program Counter: is a CPU register in the computer processor which has the address of the next instruction to be executed from memory.
    2. Register set: Temporary storage of intermediate data values as instructions.
    3. Stack space
* A thread shares with its peer thread its: 
    1. Code segment
    2. Data segment
    3. Operating-system resources
* Context switching time is minimized
* Thread support for efficient communication
* Resource Sharing is possible using Threads
* Each thread belongs to exactly one process and no thread can exist outside a process
* no system calls involved
Multi-threading is the idea of dividing a process into multiple threads reaching parallelism.
* Level threads: implemented by users
* User threads: implemented by OS