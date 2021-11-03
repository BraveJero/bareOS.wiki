## Introduction

The following work will focus on the construction of an Operative System nucleus and its resource-administration structures. It will be based on the previously developed project from Computer's Architecture. It implements IPC mechanisms, syncronization, memory management, scheduling and supporting multiple processes. This work was done using collaborative tools such as Visual Studio Live Share and Code With Me, and therefore the amount of commits of each group member does not accurately depict his work on the project.

## Environment setup:
Install the following packages before building the Toolchain and Kernel:
```bash
nasm qemu gcc make
```
## Build the Toolchain

Execute the following commands on the x64BareBones project directory:
```bash
  $ cd Toolchain
  $ make all
```
## Build the Kernel

From the x64BareBones project directory run:
```bash
  $ make all
```

or

```bash
  $ make rebuild
```

in order to clean and build once again the project.

Both of these commands will compile using the Memory Manager implementation developed by the group, based on the heap4 implementation that can be consulted in the Source section of this wiki. There is an alternative to this default Memory Manager, which is the Buddy System, and it can replace the other one by using the same commands mentioned before, and adding the flag ```MM=BUDDY```.

## Execution

For executing the project, the user should decide which executable file to run according to the OS of his/her computer:

#### For Windows: 
```bash 
  $ ./run.bat
```

#### For Linux: 
```bash
  $ ./run.sh
```

## Decisions made

The first decision we made in order to ensure the project's safety was trying to keep the original file-system structure. This group's Practical Work developed for Computer´s Architecture subject had many linking errors that could not be solved, and as not to repeat such conflict, we decided to modify Makefiles as little as possible. 

It was decided to first work on the mandatory project requirements as naively as possible, and as things progressed we did develop each implementation further. This was due to a direct recommendation from the professors, which later turned out to be really useful.

The scheduler is designed to mimic a circular list using only a regular queue. This was implemented this way because a normal queue was easier to implement and test and regular queues were required in other sections of the kernel. In our scheduler, priority is represented by how many times a process runs before the scheduler moves on to the next one, and it is determined by a number between 0 and 9: if a process has priority 0, it is run only once in each round. If a process has priority 9, it is run 10 times in each round. 

The **synchronization module** that implements semaphores was deeply related with how we developed the processes. Each semaphore stores the PIDs of each waiting process in a Queue and unblocks processes with FIFO.
> The Sync module implements acquire and release to avoid race conditions.


**Pipes** were implemented using semaphores to ensure we do not have race conditions, deadlocks or busy waiting when attempting to read from a pipe. 

The structure for semaphores was thought as a *"cafeteria"* were there could be many people in line waiting for their food (readers) and multiple chefs serving dishes (writers). This way we have 3 semaphores, one to ensure only one person waits for food at one time, another one to ensure only one chef is serving dishes at a given time, and a last one to ensure we do not have busy waiting when someone is waiting for their food.

It can be mentioned that we decided to read until we found EOF, a newline or the asked characters were reached.

> Pipes have a length of 2^16 bytes and implement a circular buffer with read and write pointers of uint16_t to simplify the implementation. The size can be modified to either be 2^8, 2^32 or 2^64 bytes long.

Regarding Memory Managers, we developed an API so that both implementations could make use of it, making the switch transparent to the kernel. Heap4 implementation was based on Infineon's implementation and Buddy system was based on Brokenthorn's implementation (both sites can be consulted in the Sources section).

## Requirements

All mandatory commands are shown in detail and with their description when calling to the `help` command.

## Limitations

There are no limitations regarding the mandatory functionalities. However, there are some things that users may try that are not supported. For example, built-in commands cannot be used on either end of a pipe and the status of background or foreground is ignored in piped commands. If so, the behavior is not determined, and might end in a blocked system. Another limitation is that PIDs are unique even when processes die, so once the testPrs is run once it cannot be run again since it creates approximately 80% of all available processes. Also, the maximum amount of arguments that you could possibly pass to a command is only 10 (that is counting for the command itself as well). All mechanisms that require memory allocation (such as semaphores, pipes or even the previously mentioned processes) have a finite amount of possible instances, which is determined by a constant.

It's important to mention that any command that tries to read from standard input cannot be run as a backgrounder. If the user does so, this will result on a blocked system.

To end this section, we would like to mention that piped command cannot be together with processes that do not end, since the shell waits for the process on the right to end before moving on. This implies that if a piped process does not end on its own (such as loop), it cannot be killed since the shell is blocked. Another limitation regarding pipes is that if the command on the right is invalid, the other will run anyway.

The tests given by the professors were slightly modified to function with how we implemented processes. This was explained in `Decisions made`.

## Comments:

The analysis with PVS_Studio and cpp-check does not report meaningful errors, and it can be tested by running:
```bash
  $ make pvs-studio-test
  $ make cpp-check-test
```

The warnings that these tests do show and the ones shown in compilation are located at the projects `/Bootloader`. They can be ignored because they represent no real threat or refer to `const` discards that are necessary.

> All the code was formatted with clang-formatter.

## Problems found

Regarding the Buddy system, at first we tried to follow Evan´s implementation that uses a circular double linked list, but we found many errors when trying to free allocated memory. We ended up implementing a linear double linked list, following Brokenthorn's implementation.

To end this report, we attach a picture of ourselves sacrificing beautiful code structure to meet a deadline (and not quite even).

![Code Structure](https://images-cdn.9gag.com/photo/aO3WnWr_700b.jpg)

## Sources

* [Infineon's implementation of heap4](https://github.com/Infineon/freertos/blob/master/Source/portable/MemMang/heap_4.c)
* [Evan's implementation of Buddy System](https://github.com/evanw/buddy-malloc/blob/master/buddy-malloc.c)
* [Brokenthorn's implementation of Buddy System](http://brokenthorn.com/Resources/OSDev26.html)
* [STANDARD C LIBRARY CODE DISK V. 2.0](https://github.com/wuzhouhui/c_standard_lib)
* [Philosopher´s implementation](https://github.com/pchapin/tutorialpthread/blob/master/philosophers.c)
* [Very useful source](https://www.instagram.com/p/CVyyFSnodLt/)
> From the standard library we extracted useful functions such as `strrchr`, `atoi`, `_Stoul` and more.
