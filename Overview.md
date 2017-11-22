**luaXroot** has been designed as a Lua binder for ROOT libraries. But it is doing much more than that.  
The Lua interpreter and the ROOT command interpreter have been combined to provide the user a powerful data processing interface and an extensive set of tools to display and manipulates graphs and histograms.  
Binders for basic system functionalities and inter-process communications (messages queues, semaphores, shared memory, memory mapped files and sockets) are integrated with helper functions.  
It is also easy to add custom classes using the provided tools, and use them from Lua scripts or directly within the command interpreter.  

The following sub-sections will focus on the different functionalities and give the relevant basic information about the Lua language. More detailed information can be found here: [Lua documentation](https://www.lua.org/manual/5.3/manual.html).

If you simply wish to read how to start an existing script and display histograms [this section](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions) is what you are looking for.

## Index of the Overview section:
- [The Lua scripting language](https://github.com/zupalex/luaXroot/wiki/Overview:-The-Lua-Scripting-Language)
  - [Introduction](https://github.com/zupalex/luaXroot/wiki/Overview:-The-Lua-Scripting-Language#introduction)
  - [Variables and types](https://github.com/zupalex/luaXroot/wiki/Overview:-The-Lua-Scripting-Language#variables-and-types)
  - [The Environment](https://github.com/zupalex/luaXroot/wiki/Overview:-The-Lua-Scripting-Language#the-environment)
  - [Tables](https://github.com/zupalex/luaXroot/wiki/Overview:-The-Lua-Scripting-Language#tables)
  - [Operators and Statements](https://github.com/zupalex/luaXroot/wiki/Overview:-The-Lua-Scripting-Language#operators-and-statements)
  - [Reading Tables](https://github.com/zupalex/luaXroot/wiki/Overview:-The-Lua-Scripting-Language#reading-tables)
  - [Functions](https://github.com/zupalex/luaXroot/wiki/Overview:-The-Lua-Scripting-Language#functions)
  - [Modules and Packages](https://github.com/zupalex/luaXroot/wiki/Overview:-The-Lua-Scripting-Language#modules-and-packages)
- [Functionalities](https://github.com/zupalex/luaXroot/wiki/Overview:-Generalities)
  - [The *TApplication*](https://github.com/zupalex/luaXroot/wiki/Overview:-Functionalitites#the-tapplication-theapp)
  - [System calls binding](https://github.com/zupalex/luaXroot/wiki/Overview:-Functionalitites#system-calls-binding)
  - [Inter-process Communications](https://github.com/zupalex/luaXroot/wiki/Overview:-Functionalitites#inter-process-communication-ipc)
  - [The ROOT Binders](https://github.com/zupalex/luaXroot/wiki/Overview:-Functionalitites#the-root-binders)
  - [Helper Functions](https://github.com/zupalex/luaXroot/wiki/Overview:-Functionalitites#helper-functions)
  - [The userlogon.lua](https://github.com/zupalex/luaXroot/wiki/Overview:-Functionalitites#the-userlogonlua)
  - [Adding Custom Calsses](https://github.com/zupalex/luaXroot/wiki/Overview:-Functionalitites#adding-custom-classes)

