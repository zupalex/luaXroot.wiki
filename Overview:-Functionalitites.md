**luaXroot** is combining the classic Lua interpreter with the ROOT interpreter.  
In practice, it translates for the end user into something which looks very similar to the Lua console command interpreter. It has exactly the same functionalities: you can type commands that will be interpreter in real time, load libraries, execute scripts...

But in the background, a ROOT *TApplication* is running. It controls all the display functionalities and is called each time a histogram or a graph needs to be drawn or updated, but also when the user interacts with the *TCanvas* to zoom in or out, change the binning, or simply move the mouse over the canvas...

## The TApplication (theApp)
Only one instance of the *TApplication* can run for one instance of **luaXroot**. It is started on a concurrent thread when **luaXroot** launched.  
A set of *messages* and *mutexes* are put in place to ensure that the user's action in the Lua command interpreter won't interfere with an action the *TApplication* is currently resolving, effectively putting action requests in a queue until they can be resolved.  
This *TApplication* instance can be accessed through calls to *theApp* either from the Lua command interpreter or from scripts loaded later. You should though never have to call it except for occasional request to manually *Update* the status of the *TApplication* instance. Basically leave that alone if you are not totally sure that you absolutely need to interact with it.

## System calls binding
Though most system calls could be done through an os.execute([insert system call]) here, some of them cannot and it is sometime more convenient to have binder to Lua functions for them.  
Please note that I abusively use the term *system call* for some functions but decided to group them with the actual system calls due to the type of operations they perform.  
These function are documented in [this section]() and include calls such as *open*, *close*, *getenv*, *fork*, *ftruncate*, *pipe*, ...

## Inter-Process Communication (IPC)
Most of the tools which allows 2 different processes to communicate together (either on the same machine or on 2 separate machines, over LAN or WAN) are described in [this section]().  
It includes message queues, semaphores, shared memory, memory mapped files and sockets.

## The ROOT binders
As you probably guessed from the previous paragraphs, direct calls to C or C++ functions are not how Lua works. It goes the same with all the ROOT functionalities and classes.  
Binders to the most useful classes are provided and [documented here]().  
It includes
- *TFile*
- *TF1*
- *TGraphErrors* (*TGraph* is treated as a *TGraphErrors* in **luaXroot**)
- *TH1D* (all 1D histograms are treated as TH1D in **luaXroot**)
- *TH2D* (all 2D histograms are treated as TH2D in **luaXroot**)
- *TCutG* (to make graphical selection on graphs)

## Helper functions
A set of helper function to make the user's life simpler are provided. These functions goes from simple macros to more complex and effective tools.  
**For example:** Often the user will want to start a task without loosing the ability the interact with the **luaXroot** session and would rather run in in the background instead. For this instance, the helper function *[StartNewTask]()* can be used to create a new thread that will run the requested task in the background while the user can still user the Lua command prompt to perform other operations. This functionality comes with a set of function to communicate with the tasks threads such as *[SendSignal]()* to send for instance a pause request to that running task.
