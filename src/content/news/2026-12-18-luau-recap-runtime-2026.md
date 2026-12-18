---
title: "Luau Recap for 2026: Runtime" 
date: 2026-12-18
---

Hello everyone\!

Another year of Luau development has passed and we got a lot of progress and changes across different Luau runtime parts.

This recap covers the Luau C API, compiler and native code generation improvements, runtime optimizations and built-in library additions. For syntax, types and tooling, see the [language recap](/news/2026-12-18-luau-recap-language-2026/).

## Updated libraries and functions

[coroutine.finally](https://rfcs.luau.org/function-coroutine-finally.html) function was added to extend the `coroutine` library with support for finalizer callbacks.

See the [language recap](/news/2026-12-18-luau-recap-language-2026/) for a usage example and the C API section below for embedding support.

New `math` library constants were introduced: `math.nan`, `math.e`, `math.phi`, `math.sqrt2` and `math.tau`.

A set of functions was added to the buffer library to handle vectors: `buffer.readvector\*f32` and `buffer.writevector\*f32` with support for 2, 3 and 4 components (in 4-wide VM configuration).

A small change was made to `math.noise` to improve precision for large input values.

## Just-in-Time bytecode inliner

Built as a separate library, we have introduced a capability for the VM to automatically determine which functions are profitable to inline at runtime. When a threshold is reached, inlining is performed for a specific call location, optimizing that individual invocation using context around that call.

It can be activated by `luau_enable_jit_inliner` and disabled by `luau_disable_jit_inliner`.

Basic optimizations are performed today with many future improvements planned.

## Changes in the compiler

On the compiler side, we have landed many improvements to function inlining:

- ability to inline callbacks passed into inlined functions  
- cost model had multiple fixes and improvements to make better decisions  
- immediately-invoked function expressions are eligible for inlining ignoring the cost model  
- removed unnecessary move instructions around inlined functions

Our next set of improvements is to reduce register pressure and allow more complex functions to compile and even avoid the 200 active locals limit.

Locals can now reuse each other's registers in a single scope. Reused locals and locals containing constants no longer count towards the limit, avoiding the annoying error in many cases.

Constant propagation has also seen multiple improvements.

- table prototypes can now have constant values included avoiding extra runtime setup cost  
- added support for constant propagation from constant tables  
- function inlining can inline functions from constant tables  
- added support for vector component access constant-folding

Finally, we have also fixed a lot of compiler bugs this year, improving our sandboxing guarantee.

## Changes in Native Code Generation

Our major change in native code generation is support for automatic VM function promotion to native based on call count at runtime, avoiding the need for manual function or module annotation.

Under that same system, code generation can also specialize a function based on statistics gathered about value tags, userdata tags and any other property we might find valuable in the future. Specializations dynamically improve performance of the code and handle cases where type annotations are not present or too complex to infer for the compiler.

A chunk of work went into improving handling of `vector` values:

- support for single-precision floating point operations to match `vector` values operations to the VM  
- native lowering of two-argument `vector.create`  
- native lowering of vector `//`  
- improved lowering of vector equality comparisons  
- improved handling of binary operations with vector values  
- improved load-store propagation of vector components  
- native lowering of `vector` library `min`/`max`/`floor`/`ceil` and `abs`

Outside of vectors, many new individual optimizations have been added:

- native lowering for 1-argument `bit32` `band`/`bor`/`bxor`/`btest`  
- improved lowering of number equality comparisons and `math.isnan`  
- improved lowering of bit32 library operations  
- improved lowering of dynamic table accesses when types are annotated  
- load-store propagation for table node and array elements  
- value numbering to remove duplicate `math` library operations  
- load-store forwarding for split stores  
- improved dead store removal  
- improved known value tag propagation across the CFG (with more improvements to come in the future)  
- merging of separate buffer length access checks

Additionally, when native code generation requires a VM exit (for example, to throw an error) the instructions needed to align native and VM state are now moved to special exit sync blocks, without slowing down native code.

We heard a lot of feedback and reduced lots of cases where native lowering failed to compile on the value spill limit.

We added support for running in environments with Pointer Authentication enabled. We also fixed bugs, including miscompilations and places where native code behaved differently from the VM.

## Runtime changes and improvements

Let's first get individual optimizations out of the way:

- improved performance of Luau metamethod lookups and calls  
- improved performance of dynamic table lookups (x\[k\]), especially for keys that are not numbers or strings  
- improved performance of table rehash, especially in mixed tables  
- improved performance of `string.split` and `string.gsub`  
- improved performance of `table.find`, `table.create` and `table.clear`  
- reduced call overhead for `pcall` and `xpcall`

We introduced a lot of C API functions this year and we recommend looking at [C API documentation](https://luau.org/api/) for details.

- `luaL_traceback` for call stack tracebacks  
- `lua_setmemorycage` allows to set a separate allocator for `buffer` values to harden against potential bugs letting buffers overwrite other data structures  
- `lua_hasfinalizers`, `lua_pushfinalizerfunction`, `lua_addfinalizer` and `userfinalizer` callback to interact with `coroutine.finally` system  
- `lua_memorydump` and `lua_allocationrate` to pace the GC and inspect the heap  
- `lua_callhook` and `lua_atbreakpoint` for better debugging  
- `lua_hascustomexecution` and `lua_incustomexecution` to work with CodeGen or a different custom execution module  
- `lua_setpointerencodekey` to setup pointer encoding to battle ASLR leaks and DoS attacks against internal string table  
- `luaL_checkudatatagged` and `lua_getuserdataname` to close a few pain points when working with userdata

In debug builds, our C API detects many more incorrect use cases to warn about issues earlier.

C APIs which push values on the stack no longer require separate calls to reserve stack space beforehand \- it is all now managed automatically, making it less error-prone to use.

`LUA_MINSTACK` still remains, but now as an optimizing reservation. `lua_checkstack`/`luaL_checkstack` can still be used to provide a custom failure message for a bulk reservation.

Tagged userdata metatables set by `lua_setuserdatametatable` no longer need to be rooted elsewhere, also reducing easy to make mistakes.

Continuing the trend of making API less error-prone, C closure names are now copied to internal storage and do not need a stable `const char*` for the lifetime of the VM.

Yieldable C call support has been extended to support protected calls as well. Built-in library implementations of `pcall`/`xpcall` are no longer a special case and can be done using the API for custom functions.

---

We have introduced a system for accelerated userdata field access and namecalls.

`lua_registeruserdatadirectaccess` allows you to set up tag-specific callbacks with a controllable cachedslot value to set up faster access which will skip the metatable machinery.

For reading specific fields, we have also added the `lua_registeruserdatadirectfieldget` system to register a direct limited field handler for additional speedup.

We added a new API for embedder-defined userdata mark functions. With `lua_setuserdatamark`, the garbage collector can notify the embedder when it marks a tagged userdata, so the embedder can mark the corresponding native object as reachable. `lua_weakref`, `lua_weakunref` and `lua_getweakref` are added to manage a new kind of references rooted in the registry as weak reference.

Finally, more miscellaneous changes that are getting hard to categorize:

- fixed `math.round` on negative zero  
- VM can be built in double-precision `vector` component mode  
- fixed OOM handling in table rehashing  
- `useratom` callback gained a `lua_State` pointer  
- `lua_newuserdatadtor` updated to get a `lua_State` pointer  
- new `onallocate`/`onfree` and `preresume`/`postresume` callbacks to build memory tracking tools around  
- security hardening and fixes

## Community

A big thank you goes to our [open source community](https://github.com/luau-lang/luau) for their contributions over the years. Some of the improvements that we have mentioned come directly from your PRs or your feedback\!
