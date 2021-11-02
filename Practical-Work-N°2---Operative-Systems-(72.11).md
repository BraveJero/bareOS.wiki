## Introduction

The following work will focus on the construction of an Operative System nucleus and its resource-administration structures. It will be based on the previously developed Final Work for Computer's Architecture subject, adding IPC mechanisms, syncronization, memory management, scheduling and supporting multiple processes. This work was done using collaborative tools such as Visual Studio Live Share and Code With Me, and therefore the amount of commits of each group member does not accurately depict his work on the project. 

## Compilation

The project can be compiled using the following command:

```make all```

or

```make rebuild```

in case the user wants to recompile the project.

Both of these commands will compile using the Memory Manager implementation developed by the group, based on the heap4 implementation that can be consulted in the Source section of this wiki. There is an alternative to this default Memory Manager, which is the Buddy System, and it can replace the other one by using the same commands mentioned before, and adding the flag ```MM=BUDDY```.

## Execution

For executing the project, the user should decide which executable file to run according to the OS of his/her computer:

For Windows: ```$> ./run.bat```

For Linux: ```$> ./run.sh```

## Decisions made

The first decision we made in order to ensure the project's safety was trying to keep the original file-system structure. This group's Practical Work developed for Computer´s Architecture subject had many linking errors that could not be solved, and as not to repeat such conflict, we decided to modify Makefile's as little as possible. 

## Requirements

All mandatory commands are shown in detail and with their description when calling to the help command.

## Limitations

There are no limitations regarding the mandatory functionalities. However there are some things that users may try that are not supported. For example, built-in commands cannot be used on either end of a pipe and the status of background or foreground is ignores in piped commands. If so, the behavior is not determined, and might end in a blocked system. Another limitation is that PIDs are unique even when processes die, so once the testPrs is run once it cannot be run again since it creates approximately 80% of all available processes. Also, the maximum amount of arguments that you could possibly pass to a command is only 10 (and that is counting for the command itself as well). All mechanisms that require memory allocation (such as semaphores, pipes or even the previously mentioned processes) have a finite amount of possible instances, which is determined by a constant.

## Problems found

Regarding the Buddy system, at first we tried to follow Evan´s implementation that uses a circular double linked list, but we found many errors when trying to free allocated memory. We ended up implementing a linear double linked list, trying to follow Brokenthorn's implementation.

To end this report, we attach a picture of ourselves sacrificing beautiful code structure to meet a deadline (and not quite even).

![Code Structure](https://images-cdn.9gag.com/photo/aO3WnWr_700b.jpg)

## Sources

* [Infineon's implementation of heap4](https://github.com/Infineon/freertos/blob/master/Source/portable/MemMang/heap_4.c)
* [Evan's implementation of Buddy System](https://github.com/evanw/buddy-malloc/blob/master/buddy-malloc.c)
* [Brokenthorn's implementation of Buddy System](http://brokenthorn.com/Resources/OSDev26.html)
