**very nice introduction about concurrency**
>The speed issue sounds simple at first: If you want a program to run faster, break it into 
pieces and run each piece on a separate processor. Concurrency is a fundamental tool for 
multiprocessor programming. Now, with Moore’s Law running out of steam (at least for 
conventional chips), speed improvements are appearing in the form of multicore processors 
rather than faster chips. To make your programs run faster, you’ll have to learn to take 
advantage of those extra processors, and that’s one thing that concurrency gives you.
 
>If you have a multiprocessor machine, multiple tasks can be distributed across those 
processors, which can dramatically improve throughput. This is often the case with powerful 
multiprocessor Web servers, which can distribute large numbers of user requests across 
CPUs in a program that allocates one thread per request. 

>However, concurrency can often improve the performance of programs running on a single 
processor. 

>This can sound a bit counterintuitive. If you think about it, a concurrent program running on 
a single processor should actually have more overhead than if all the parts of the program ran 
sequentially, because of the added cost of the so-called context switch (changing from one 
task to another). On the surface, it would appear to be cheaper to run all the parts of the 
program as a single task and save the cost of context switching. 

>The issue that can make a difference is blocking. If one task in your program is unable to 
continue because of some condition outside of the control of the program (typically I/O), we 
say that the task or the thread blocks. Without concurrency, the whole program comes to a 
stop until the external condition changes. If the program is written using concurrency, 
however, the other tasks in the program can continue to execute when one task is blocked, so 
the program continues to move forward. In fact, from a performance standpoint, it makes no 
sense to use concurrency on a single-processor machine unless one of the tasks might block. 

>A very common example of performance improvements in single-processor systems is event driven programming. Indeed, one of the most compelling reasons for using concurrency is 
to produce a responsive user interface. Consider a program that performs some long-running 
operation and thus ends up ignoring user input and being unresponsive. If you have a "quit" 
button, you don’t want to be forced to poll it in every piece of code you write. This produces 
awkward code, without any guarantee that a programmer won’t forget to perform the check. 

>Without concurrency, the only way to produce a responsive user interface is for all tasks to 
periodically check for user input. By creating a separate thread of execution to respond to 
user input, even though this thread will be blocked most of the time, the program guarantees 
a certain level of responsiveness. 

>The program needs to continue performing its operations, and at the same time it needs to 
return control to the user interface so that the program can respond to the user. But a 
conventional method cannot continue performing  its operations and at the same time return 
control to the rest of the program. In fact, this sounds like an impossibility, as if the CPU 
must be in two places at once, but this is precisely the illusion that concurrency provides (in 
the case of multiprocessor systems, this is more than just an illusion). 

>One very straightforward way to implement concurrency is at the operating system level, 
using processes. A process is a self-contained program running within its own address space. 
A multitasking operating system can run more than one process (program) at a time by 
periodically switching the CPU from one process to another, while making it look as if each 
process is chugging along on its own. Processes are very attractive because the operating 
system usually isolates one process from another so they cannot interfere with each other, 
which makes programming with processes relatively easy. In contrast, concurrent systems 
like the one used in Java share resources like memory and I/O, so the fundamental difficulty 
in writing multithreaded programs is coordinating the use of these resources between 
different thread-driven tasks, so that they cannot be accessed by more than one task at a 
time. 

>Here’s a simple example that utilizes operating system processes. While writing a book, I 
regularly make multiple redundant backup copies of the current state of the book. I make a 
copy into a local directory, one onto a memory stick, one onto a Zip disk, and one onto a 
remote FTP site. To automate this process,I wrote a small program (in Python, but the 
concepts are the same) which zips the book into a file with a version number in the name and 
then performs the copies. Initially, I performed all the copies sequentially, waiting for each 
one to complete before starting the next one. But then I realized that each copy operation 
took a different amount of time depending on the I/O speed of the medium. Since I was using 
a multitasking operating system, I could start each copy operation as a separate process and 
let them run in parallel, which speeds up the execution of the entire program. While one 
process is blocked, another one can be moving forward. 

>This is an ideal example of concurrency. Each task executes as a process in its own address 
space, so there’s no possibility of interference between tasks. More importantly, there’s no 
need for the tasks to communicate with each other because they’re all completely 
independent. The operating system minds all the details of ensuring proper file copying. As a 
result, there’s no risk and you get a faster program, effectively for free.