# What is a process?
1. A process is basically a program in execution. A program executed several times creates multiple processes (instances) of a program
2. It represents the basic unit of work to be implemented in the system. 
3. we write our computer programs in a text file and when we execute this program, it becomes a process that performs all the tasks mentioned in the program.
4. Process have contexts (attributes that are unique to each process which is also known as the process control block - PCB)
5. For processes to run concurrently their contexts need to be saved, loaded or unloaded

|    Component        |  Description        |
| ------------------- | ------------------- |
|  Stack              | Contains temporary data such as method/function parameters, return address and local variables |
|  Heap               | dynamically allocated memory to a process during its run time  |
|  Data               | section containing the global and static variables |
|  Text               | This includes the current activity represented by the value of Program Counter and the contents of the processor's registers. |

 ![image](https://user-images.githubusercontent.com/62228465/150008308-1d3bb193-29e0-4b42-aa27-9f1f30b41a24.png)

| [Characteristics of a Process](https://www.geeksforgeeks.org/introduction-of-process-management/) |  Description        |
| ------------------- | ------------------- |
|  Process ID         | A unique identifier  assigned by the operating system|
| Process state   | ![image](https://user-images.githubusercontent.com/62228465/150402870-118374c9-1b86-4fb0-8115-2ef262601f33.png) |
|  Accounts information      | |
|  I/O status information   | devices allocated to the process, open files, etc |
|  CPU scheduling information   | for example, priority (Different processes may have different priorities, for example, a shorter process assigned high priority in the shortest job first scheduling) |
