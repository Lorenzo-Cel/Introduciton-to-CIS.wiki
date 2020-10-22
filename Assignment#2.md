https://github.com/Lorenzo-Cel/Introduciton-to-CIS/wiki

Second Assignment Intro to CIS



- Abstract: 
Multi-Threading in Operating Systems

- Introduction: 
Nowadays, computers are able to have more than one core in the CPU (Central Processing Unit) working simultaneously, increasing the computer's processing speed. To increase the computation speed for single-core computers, threads were invented. Threads are a sequence of instructions that can be managed by the scheduler, a part of the operating system. These instructions are still used currently, even for multi-core computers, to increase their performance. Multi-Threading is the capacity of the CPU the manages more than one thread, incrementing the speed and performance of the computers.

- Methodology: 
To understand better how the thread and Multithreading work, an explanation of the difference between thread and process is necessary: First of all, a process is an application in execution which is loaded into the RAM. It can be also divided into different units which are known as Threads. On the other hand, a thread can be defined as a smaller process in a process, so, in other words, a group of threads is a process. Another difference between them is the weight: the process tends to be really heavy, requiring much more intense resources. Instead, threads are considerably lighter, making the job for the CPU easier. The last main difference is their aptitude to solve problems: if a prosess is blocked, there will be no chance to execute another process until the first process is unblocked. For threads there is not this type of issue, because while a thread is stuck, another thread is going to run to do the same task. The picture below shows perfectly how process and threads are different even tough they work together [Process and Threads]
[Process and Threads](https://github.com/Lorenzo-Cel/Introduciton-to-CIS/blob/master/Process%20and%20threads.gif)
Multi-Threading generally assigns more than one thread on the same task, so they will work together making the task easier and faster. These threads share the same address space, even though each of one has its own stack of variables. Sometimes, each thread is assigned for a different aspect of the same task. That allows a program to keep running in case a thread should be blocked or if the program requires a long operation. One of the most important features of multi-threading is its integration with the Kernel. It is a program which represents the core of the operating system. it is able to control everything that concerns the system and everything which is in the system. In a few words, the Kernel is the program which allows the communication between the hardware of the computer and all the applications that run on the pc. The operating system supports directly the kernel threads and every single application can be multithreaded. They are able to maintain the context of the information for the process, making it easier to execute the process.

- Results: 
As a resolut, nowaday multitasking is become a synonym of “efficiency” and multithreading confirms it, with its ability to speed up the computer but, it has some pros and cons: As pros there are the ability to improve the computer performance, make simpler an execution of a heavy application and have a better management of the cache and the CPU. On the other hand, there are some cons like: the debugging is more complex to do, increases the difficulty writing a program and sometimes can happen to have unpredictable results.

- Conclusion: 
In conclusion, the use of threads and multithreading have become necessary since the single-core generation. They improve the performance of the computer, making heavy and complex applications easier and lighter for the CPU.

- Future work: 

A really good future work can be the improvement of the debugging, making it easier, faster and less complex to do.
