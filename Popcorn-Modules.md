Popcorn Modules
==============
The purpose of this page is to cover the key aspects of Popcorn and its core modules. We encourage you to look at the RFC patch released in April for details on all kernel module modifications. Another way to quickly navigate the Popcorn modifications in your local environment is by searching for CONFIG_POPCORN.

Popcorn Linux three key components are:

1.  Message Layer
2.  Process Server
3.  VMA & Page Server
    
## Message Layer

Popcorn views compute resources as nodes. Each Popcorn node may be multiple cores running an instance of the Linux kernel. Each node registers itself in the network via the message layer TCP/IP socket. Through the message layer interface Popcorn processes may communicate with each other using Popcorn type messages. These messages are used to implement VMA coherency, signal process migration and exit as well as manage the necessary distributed locks. 

The key components for the message layer may be found at:

```
drivers/msg_layer/socket.c
kernel/popcorn/pcn_kmsg.c
include/popcorn/pcn_kmsg.h [contains list of message types defined by pcn_kmsg_type]
```
When installing ```msg_socket.ko```, the compiled kernel module, nodes register with each other to allow for popcorn applications to use the distributed thread migration resources. You may view and example of the node setup and message layer loading [here](https://github.com/ahughes12/popcorn-tooling/blob/master/compile.sh). Our [getting started page](https://github.com/ahughes12/popcorn-tooling/wiki/Getting-Started) has a full explanation on how we use this particular script to load the message layer and setup Popcorn Linux.

## Process Server

This version of Popcorn Linux adds three system calls. 

```
popcorn_migrate: allows user to migrate a thread to another popcorn registered node.
popcorn_get_node_info: get status information on popcorn registered nodes.
popcorn_get_thread_status: get status information of current distributed thread.
```

The code base for these may be found at: ``` kernel/sched/core.c``` 

The ```popcorn_migrate()``` system call, calls  ```process_server_do_migration() ``` located at ```kernel/popcorn/process_server.c```. The function ```process_server_do_migration()``` subsequently calls the function ```do_migration()```. This call stack eventually invokes a kernel thread called ```remote_thread_main()``` which executes the thread migration. If the thread was migrated away and is returning to its home node, then ```do_back_migration()``` is called instead. 

The ```process_server.c``` module could be considered the core of Popcorn Linux. As the name suggests, it processes most popcorn incoming and outgoing messages. To do this, is uses two work queues, ```popcorn_ordered_wq``` and ```popcorn_wq```. Functions of the main "server" modules, ```process_server.c```, ```page_server.c``` and ```vma_server.c``` all register bottom side processing of data to these two work queues. In ```init.c``` you may find the initialization routines of these work queues, as well as the server function initialization. These functions are hooked to a function pointer table maintained by ```pcn_kmsg_cbftns``` defined at ```pcn_kmsg.c``` (see [Message Layer](#message-layer)). When the message layer socket's receive handler services a signal, it then calls upon the popcorn kernel message module to invoke the proper processing function from this function pointer table. 

Work is tracked via a ```remote_context``` struct introduced by Popcorn Linux. This struct also contains necessary information to implement the VMA coherency protocol. As such, this struct is embedded in ```task_struct``` and ```mm_struct``` and forms part of the memory management modifications necessary to achieve dynamic thread migration. This topic is discussed in the next section. 

## VMA & Page Server

### VMA Server

Popcorn Linux implements software-based distributed  shared memory by extending Linux's virtual memory subsystem,  and enables processes on different machines to observe a common and coherent virtual address space. Coherency of virtual memory pages of different hosts is ensured using a reader-replicate/writer-invalidate, page-level consistency protocol. The VMA server's job is to implement the aforementioned protocol.  Currently this work is fully managed at the origin node. Remote delegation of VMA operations is not supported except for MUNMAP. VMA operations are scheduled via work queues. The VMA server may be found at ```kernel/popcorn/vma_server.c```. 

### Page Server

Popcorn threads execute in a distributed manner, thus pages may fall into an inconsistent state. A few examples may be, A) A new page is created in a remote node, and is needed at the origin node, after back migration. B) A page has been changed in one node, the thread migrates to a previous node where it had executed code, and attempts to read the remotely modified page. As part of the coherent VMA space, the page server takes care of managing page consistency. Page server must mark pages invalid when applicable, handle faults and verify ownership. The page server may be found at ```kernel/popcorn/page_server.c```. 