## Introduction

The following work will focus on the construction of an Operative System nucleus and its resource-administration structures. It will be based on the previously developed Final Work for Computer's Architecture subject, adding IPC mechanisms, syncronization, memory management, scheduling and supporting multiple processes. This work was done using collaborative tools such as Visual Studio Live Share and Code With Me, and therefore the amount of commits of each group member does not accurately depict his work on the project. 

## Compilation

The project can be compiled using the following command:

```make all```

or

```make rebuild```

Both of these commands will compile using the Memory Manager implementation developed by the group, based on the heap4 implementation that can be consulted in the Source section of this wiki. There is an alternative to this default Memory Manager, which is the Buddy System, and it can replace the other one by using the same commands mentioned before, and adding the flag ```MM=BUDDY```.

## Execution

For executing the project, the user should decide which executable file to run according to the OS of his/her computer:

For Windows: ```$> ./run.bat```

For Linux: ```$> ./run.sh```

## Decisions made



## Requirements



## Limitations



## Problems found

Regarding the Buddy system, at first we tried to follow Evan´s implementation that uses a circular double linked list, but we found many errors when trying to free allocated memory. We ended up implementing a linear double linked list, trying to follow Brokenthorn's implementation.

## Sources

* [Infineon's implementation of heap4](https://github.com/Infineon/freertos/blob/master/Source/portable/MemMang/heap_4.c)
* [Evan's implementation of Buddy System](https://github.com/evanw/buddy-malloc/blob/master/buddy-malloc.c)
* [Brokenthorn's implementation](http://brokenthorn.com/Resources/OSDev26.html)
