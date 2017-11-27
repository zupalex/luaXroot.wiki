Two categories of built-in functions are described in this page.  

- [Lua binders for C functions](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#lua-binders-for-c-functions).
  - [System calls and basic functions](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#system-calls-and-basic-functions)
    - [Lua libraries](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#lua-libraries)
    - [**luaXroot** additions](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#luaxroot-additions)
- ["Pure" Lua functions](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions#pure-lua-functions).

# Lua binders for C functions
## System calls and basic functions
### Lua libraries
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

### **luaXroot** additions



[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)

# "Pure" Lua functions



[go back to top](https://github.com/zupalex/luaXroot/wiki/Built-in-Functions:-General-Functions)