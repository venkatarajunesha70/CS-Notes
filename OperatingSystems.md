# Operating systems
An **Operating System(OS)** is a software that manages and handles hardware and software resources of a computing device.

# Types of Operating Systems
1. `Batch Operating` System is designed to handle large groups of similar jobs efficiently.
2. `Multi-Programming Operating System`, multiple programs run in memory at the same time. 
3. `Multi-tasking/Time-sharing Operating systems` is a type of multiprogramming system where each process runs in a round-robin manner. 
4. `Multi-Processing OS` is a type of Operating System in which more than one CPU is used for the execution of processes. ex: UNIX, Linux (Ubuntu, Red Hat, Debian), macOS
5. `Distributed operating systems` connects multiple independent computers through a shared communication network.
6. `Network Operating System (NOS)` runs on a server and manages data, users, security, applications, and other network functions. It allows shared access to files, printers, and resources within a small private network.(loosely coupled)
7. `Real-time Operating systems` the time interval required to process and respond to inputs is very small. This time interval is called response time. Real-time systems are used when there are time requirements that are very strict like missile systems, air traffic control systems, robots.
8. `Mobile operating systems` are designed specifically for mobile devices such as smartphones and tablets.

# Kernel in Operating System
A kernel is the core part of an operating system. It acts as a bridge between software applications and the hardware of a computer.Facilitates communication between hardware and user applications. Ensures efficient and secure multitasking. Manages system stability and prevents unauthorized resource access.kernel is the first part of the OS loaded into memory during boot, and it stays resident while the system is running.

# Types of Kernel
1. `Monolithic kernel:` all OS services run in kernel space → fast, but less fault-isolation. Example: Unix, Linux, Open VMS, XTS-400 etc.
2. `Microkernel:` minimal kernel functionality; most services moved to user space -> better reliability, but more overhead. Example: Minix 3 and Mach (true microkernel versions like Mach 3.0)
3. `Hybrid kernel:` mixes monolithic + microkernel ideas; some services in kernel for speed, others isolated for safety. Example: Windows NT family (Windows 2000, XP, Vista, 7, 8, 10 etc.), macOS / XNU, React OS and Haiku OS
4. `Nanokernel:` extremely minimal kernel, providing only basic hardware abstraction; everything else outside. Example: Nemesis and MIT Exokernel projects like XOK, Aegis
5. `Exokernel:` Design where the OS handles only protection (security and safety between programs). It gives applications direct access to hardware resources instead of managing them itself. Example: MIT Exokernel, Xok , ExOS .

# Functions of Kernel
- Process Management : Scheduling and execution of processes.
- Memory Management : Allocation and deallocation of memory space, managing virtual memory, handling memory protection and sharing.
- Device Management : Managing input/output devices, providing a unified interface for hardware devices and handling device driver communication.
- File System Management : Managing file operations and providing a file system interface to applications.
- Resource Management : Managing system resources (CPU time, disk space, network bandwidth). It allocating and deallocating resources as needed.
- Security and Access Control : Enforcing access control policies like user permissions and authentication.
- Inter-Process Communication : Facilitating communication between processes by providing mechanisms like message passing and shared memory.

# System call
A system call is the controlled interface that a user-space program uses to request privileged services or hardware access from the operating system kernel.
Without system calls, every program would need its own way to access hardware, leading to inconsistent and insecure systems

`System calls do not always cause context switching. They primarily involve a mode switch from user mode to kernel mode. A context switch happens only when the calling process is blocked, not during every system call.`

# Types of System Calls
![types of system calls](./syscalls_types.webp)



