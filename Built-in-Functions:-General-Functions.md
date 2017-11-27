- [System calls and basic functions](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#system-calls-and-basic-functions)
  - [Lua libraries](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#lua-libraries)
  - <details><summary><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#luaxroot-additions"><b>luaXroot</b></a></summary>
    <ul>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#sysopen)">SysOpen</a></li>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#sysclose)">SysClose</a></li>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#sysftruncate)">SysFtruncate</a></li>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#sysread)">SysRead</a></li>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#syswrite)">SysWrite</a></li>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#sysdup)">SysDup</a></li>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#sysdup2)">SysDup2</a></li>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#makepipe)">MakePipe</a></li>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#makefifo)">MakeFifo</a></li>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#sysftok)">SysFtok</a></li>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#sysselect)">SysSelect</a></li>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#sysexec)">SysExec</a></li>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#sysfork)">SysFork</a></li>
    </ul></details>
- [Inter-Process Communications](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#inter-process-communications)
  - <details><summary><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#messages-queues">Message Queues</a></summary>
    <ul>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#msgget">MsgGet</a></li>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#msgsnd">MsgSnd</a></li>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#msgrcv">MsgRcv</a></li>
    <li><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#msgclt">MsgCtl</a></li>
    </ul></details>
  - <details><summary><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#semaphores">Semaphores</a></summary>
    <ul>
    <li><a href=""></a></li>
    </ul></details>
  - <details><summary><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#shared-memory-segments)">Shared Memory Segments</a></summary>
    <ul>
    <li><a href=""></a></li>
    </ul></details>
  - <details><summary><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#memory-mapped-files">Memory Mapped Files</a></summary>
    <ul>
    <li><a href=""></a></li>
    </ul></details>
  - <details><summary><a href="https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#sockets">Sockets</a></summary>
    <ul>
    <li><a href=""></a></li>
    </ul></details>

# System calls and basic functions
## Lua libraries
Lua includes an interface to call some system functions. The [*os* library](https://www.lua.org/manual/5.3/manual.html#6.9).  
A useful function is for instance the *getenv* function allowing you to retrieve environment variables from a Lua script
```
   os.getenv("ROOTSYS")    -- will return the path the the ROOT installation
```
Lua also includes:
- a [*math*](https://www.lua.org/manual/5.3/manual.html#6.7) library with common and useful mathematical functions.
- a [*io*](https://www.lua.org/manual/5.3/manual.html#6.8) library to perform classic input/output operations (opening a file, closing a file, reading from a file, writing...)
- a [*string*](https://www.lua.org/manual/5.3/manual.html#6.4) library It of course has functions to format a string as [the C function *printf*](http://www.cplusplus.com/reference/cstdio/printf/) would do with *string.format* or function to search for patterns or extract substrings...

The *string* library has surprising additional functionalities. It can be used to encode and decode binary data using the "*string.pack*" and "*string.unpack*" functions ([more about this here]()).

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

## **luaXroot** additions

**luaXroot** also offers binders to most of these system calls and basic functions.  
Below are a list of these functions with a description and their arguments list.
 
- Each argument is specified using the following nomenclature: <type, default value if any>  
examples: \<integer\>, \<float, 3.14157\>, \<string, "O_RDONLY | O_NONBLOCK"\>, ...
- A *[o]* in front of an argument means that it's optional.
- Some functions takes an arguments table. In this case the arguments are enclosed with *{ ... }*. Each argument inside the table has a name that **MUST** be specified when calling the function. The advantage of arguments tables is that optional arguments can be omitted completely when calling the function, and passed in any order.

### *SysOpen*
({**name=**\<string\>, *[o]* **flags**=\<string, "O_RDONLY | O_NONBLOCK"\>, *[o]* **mode**=\<string, "0666"\>})  
*Return values*: **int**

Returns an integer corresponding to the [file descriptor](https://en.wikipedia.org/wiki/File_descriptor) associated to the opened file.  
Takes an arguments table.  
You might want to use this function instead of the *io.open* if you want more controls over how the file is opened (permissions, ...)
*name*: the name of the file
*flags*: define how the file will be opened ("O_RDONLY" for read only, "O_RDWR" for read and write, ...). They have to be given as a string. Bitwise AND and OR operations are possible (e.g. "O_RDONLY | O_NONBLOCK"). See [this page](https://linux.die.net/man/3/open) for the different flags.  
*mode*: permission on the file given as a string (default "0666")  

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

### *SysClose* 
(\<int\>)  
*Return values*: **nil**

Closes the file associated to the file descriptor passed as the first argument.

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

### *SysFtruncate*
({**fd**=\<int\>, **size**=\<int\>})  
*Return values*: **nil**

Causes the file associated to the file descriptor *fd* to be truncated to exactly the size specified by *size*.  
It If the file previously was larger than this size, the extra data is lost. If the file previously was shorter, it is extended, and the extended part reads as null bytes ('\0').  
The file offset is not changed.  
[more information](https://linux.die.net/man/2/ftruncate)

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

### *SysRead*
({**fd**=\<int\>, *[o]* **size**=\<int\>})  
*Return values*: **string**, **int**

Read *size* bytes from the file corresponding to the file descriptor *fd*. If *size* is not specified, read all the available data.  
It returns the read data as a string, followed by the amount of bytes read.

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

### *SysWrite* 
({**fd**=\<int\>, **data**=\<string\>, *[o]* **size**=\<int\>})  
*Return values*: **int**

Write *size* bytes from the string *data* to the file associated to the file descriptor *fd*. If *size* is not specified, it writes all the available data.  
It returns the amount of bytes written.

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

### *SysDup* 
(\<int\>)  
*Return values*: **int**

Creates a copy of the file descriptor given as the first argument using the lowest-numbered unused file descriptor.  
It returns that new file descriptor.

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

### *SysDup2*
(\<int\>, \<int\>)  
*Return values*: **nil**

Performs the same operation as [SysDup]() but using the file descriptor provided as second argument instead of the lowest-numbered unused one.

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

### *MakePipe*
()  
*Return values*: **int**, **int**

Creates a pipe between 2 file descriptors and returns them (the first one is the input of the pipe, the second one is the ouput).

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

### *MakeFifo*
({**name**=\<string\>, *[o]* **mode**=\<string, "0777"\>})  
*Return values*: **nil**

Create a FiFo using the *name* argument.  
*mode* is the permission

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

### *SysFtok*
({**pathname**=\<string\>, *[o]* **id**=\<int, 90\>})  
*Return values*: **int**

Generates a key using the *pathname* argument. This key is used to initiate [Semaphores](), [Messages Queues]() or [Shared Memory Segments]().  
*id* is used only if more than 1 key need to be generated using the same file

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

### *SysSelect*
({*[o]* **read**=\<table\>, *[o]* **write**=\<table\>, *[o]* **exception**=\<table\>})  
*Return values*: **table**, **table**, **table**

Allows to monitor multiple file descriptors simultaneously, and check whether any of these is *ready* for one of the following operations: read, write and exceptions.  
The file descriptors you wish to monitor should be placed in tables and passed in the matching category.  
When *SysSelect* returns, it returns 3 tables/nil values. The first value is either **_nil_** (if no file descriptor was ready to be read or if none were being monitored for read operation) or a table containing all the file descriptors ready to be read. The second value return is the same for the write operation and the third is for the exception operation.  
For a detailed description of the *select* C function, [click here](http://man7.org/linux/man-pages/man2/select.2.html).

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

### *SysExec*
({**file**=\<string\>, **args**=\<table\>, *[o]* **env**=\<table\>})  
*Return values*: **nil**

Execute the process corresponding to the command *file* with the arguments *args*. The first argument in the *args* table must be the command to execute. It is often redundant with the *file*.  
A list of environment variables can be passed in *env*.  
For instance, one could run the *echo* command inside a Lua script
```
   SysExec({file="echo", args={"echo", "Hellow World"}}) -- will display on screen "Hello World" and terminate the process
```
[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

### *SysFork*
({**fn**=\<function\>, *[o]* **args**=\<table\>, *[o]* **preinit**=\<function\>})  
*Return values*: **nil**

[Fork](http://man7.org/linux/man-pages/man2/fork.2.html) the process and execute the function *fn* with the arguments *args* in the child process.  
This can be used to start a new task in the background. Note that this function duplicates the process and does not create a new thread. It's usage is very specific and does not allow further communication with the forked process from the master process. [*StartNewTask*]() should be the preferred method when one wants to start a new background task.  
Example
```
   local EchoFn = function(message)
      SysExec({file="echo", args={"echo", message}})
   end

   SysFork({fn=EchoFn, args={"Hello World"}}) -- Will create a clone of the current process. 
                                              -- The cloned process will execute the command *echo "Hello World"* 
                                              -- and terminate while the master process whill keep on running.
```

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

# Inter-Process Communications
**luaXroot** offer binders for the different inter-process communication tools

## Messages Queues
**luaXroot** proveds "raw" bindings for the Messages Queues functions as well as wrapper and helper functions.  
The "raw" binders are presented first: [*MsgGet*](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#msgget), [*MsgSnd*](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#msgsnd), [*MsgRcv*](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#msgsnd), [*MsgCtl*](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#msgctl)

<p style="font-size:150%;color:#7124B1">"Raw" binders</p>

### *MsgGet*
({**key**=\<int\>, *[o]* **flags**=\<string\, "IPC_CREAT | IPC_EXCL | 0666">})  
*Return values*: **int**

Create or retrieve a message queue using the key provided by the argument *key* and returns its ID. The fact that the message queue is created or not depends on the *flags* specified. See this link for a [list of the possible flags](http://pubs.opengroup.org/onlinepubs/7908799/xsh/sysipc.h.html).

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

### *MsgSnd*
({**msgid**=\<int\>, **data**=\<table\>, *[o]* **mtype**=\<int\, 0>, *[o]* **flags**=\<string\>})  
*Return values*: **nil**

Send the message contained in the table *data* to the message queue identified by *msgid*.
The *data* argument is a table containing itself 2 subtables:  
*data*={**format**=\<table\>, **values**=\<table\>}  
*format* is the string identifier of the elements inside the message.  
*values* are the values of the elements inside the message.  
Example
```
   [... Some code before generating a key msgkey ... ]

   mid = MsgGet({key=msgkey})

   local message_vals = { 3.14157, "Hello World", true, -8 }
   local message_format = { "float", "string", "bool", "int" }

   local message = { format=message_format , values=message_vals }

   MsgSnd( { msgid=mid, data=message } )
```

For an explanation about *mtype* and *flags* (optionnal arguments) see [this link](http://man7.org/linux/man-pages/man2/msgop.2.html).

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

### *MsgRcv*
({**msgid**=\<int\>, **format**=\<table\>, *[o]* **mtype**=\<int\, 0>, *[o]* **flags**=\<string\>})  
*Return values*: **table**, **bool**

Receive the message in the message queue identified by *msgid*. It uses the *format* table to determine how to read the message, similarly to the [*MsgSnd*](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#msgsnd) function.

For an explanation about *mtype* and *flags* (optionnal arguments) see [this link](http://man7.org/linux/man-pages/man2/msgop.2.html).

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

### *MsgCtl*
({**msgid**=\<int\>, **cmd**=\<int\>})  
*Return values*: **nil** OR **table** (depending on *cmd* argument)

Perform the operation identified by *cmd* on the message queue identified by *msgid*.  
The supported operations are:
- IPC_STAT: get statistics about the message queue
- IPC_RMID: mark the message queue for deletion

These operations are described [here](http://man7.org/linux/man-pages/man2/msgctl.2.html).

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

## Helpers and Wrappers
Most of these functions are registered in the table *mgsq*

### *PrintMessagesQueueHelp*
()
*Return values*: **nil**

Display help on creating or getting a message queue.

### *msgq.ListActiveMsgqs*
()
*Return values*: **nil**

Print a list of the active messages queues and provide statistics.

### *MsgqObject*
A Lua Class used to manipulate more easily messages queues.

##### Members
- *path*: path to the message queue file (if any).
- *fd*: file descriptor of the message queue file (if any).
- *key*: key used to open the message queue.
- *id*: identifier of the message queue.
- *size*: size in bytes of the messages sent and received.
- *owner*: whether or not the MsgqObject is the owner of the message queue

##### Methods
- *Receive*(\<table\>, \<int\>, \<string\>)
    Receive a message using:
      - argument 1 as the [*format* table](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#msgsnd)
      - argument 2 as *mtype*
      - argument 3 as *flags*

### *msgq.CreateMsgq*
()
*Return values*: **MsgqObject**

## Semaphores

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

## Shared Memory Segments

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

## Memory Mapped Files

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

## Sockets

[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)