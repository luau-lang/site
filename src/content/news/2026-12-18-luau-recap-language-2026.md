---
title: "Luau Recap for 2026: Language" 
date: 2026-12-18
---

Hello everyone\!

2026 was a big year for Luau. In this part of the recap, we'll cover the language, the type system and the ecosystem around it: new syntax, a stable release of Lute and a new way for the community to shape the language. Runtime, compiler and native code generation changes are covered in their own post.

## Conditional bindings

Checking that a value exists and then using it is an extremely common pattern in Luau code, and it usually means declaring a variable outside the `if` and nesting deeper and deeper. With `if local`, the variable is declared as part of the condition and is only in scope where it can be used:

```lua
if local character = player.Character then
    if local humanoid = character:FindFirstChildWhichIsA("Humanoid") then
        if local rootPart = humanoid.RootPart then
            ...
        end
    end
end
```

The bound variable is type-narrowed (a `string?` becomes a `string`), and `if const` gives you a binding that cannot be reassigned. We also added the same thing to `while`:

```lua
while local job = table.remove(pendingJobs) do
    job()
end
```

Conditional bindings are fully released and available in live experiences and in Studio. For this initial version, a binding takes a single name and a single value, so multiple returns like `if local ok, result = pcall(f)` and compound conditions are not supported yet.

See the [Conditional Bindings RFC](https://github.com/luau-lang/rfcs/blob/if_local/docs/syntax-conditional-bindings.md) and the [DevForum announcement](https://devforum.roblox.com/t/full-release-conditional-bindings-if-local-and-while-local/4918297) for more information.

## `export` and cyclic requires

Modules have always worked by building a table and returning it. Now there is another option: `export`.

```lua
-- MathUtils.luau
export function double(value: number): number
    return value * 2
end
```

You can export top-level variables, constants, functions and types. Luau collects them into the table returned by `require`, so existing consumers do not need to change, and modules that return a table keep working as before. Exported modules are frozen once loaded.

Exports also make cyclic requires possible. Previously, two modules that required each other produced an error. Now, as long as every module in the cycle uses `export`, they can reference each other, provided that cross-module accesses happen inside functions that run after loading rather than at the top level of the module. We still recommend avoiding cycles where you can, but now you can express them with clear rules and type-checker support instead of lazy `require` calls.

Both features are in Studio Beta under "Luau Modularity" in Studio's Beta Features. See the [export RFC](https://rfcs.luau.org/export-keyword.html), the [cyclic require RFC](https://rfcs.luau.org/support-for-cyclic-requires.html) and the [DevForum post](https://devforum.roblox.com/t/studio-beta-luau-modularity-export-values-and-cyclic-requires/4988432).

## Lute 1.0

On April 16, we released [Lute](https://lute.luau.org/) 1.0, the first stable release of our standalone runtime for general-purpose programming in Luau! Lute provides file system access, HTTP and WebSocket networking, cryptography, process management and a standard library under `@std`, along with a test runner, a linter and type checker in one CLI.

Since 1.0, there have been regular nightly builds and fixes, new lints for new syntax, and ongoing work on a package registry. We are still gathering feedback on the new APIs, so please give it a try.

## Type system and the new solver

Most of this year's type system work was about making the new solver faster, more predictable and more robust. `luau-analyze` now uses the new solver by default, and we fixed a long list of issues reported by the community, including higher-order generic functions, refinements through loops, and bidirectional inference for tables and unions.

Some of the other changes:

* Read-only indexers with `{read T}` and `{read [K]: V}` let functions accept arrays covariantly if they do not write to them.  
* Type functions can now use `pcall` and `xpcall`, and `type:issubtypeof` was added.  
* `declare class` is being retired in favor of `declare extern type`. If you are still using the old syntax in definition files, please migrate.  
* Errors are clearer when a read-only or write-only table is passed where a read-write property is required, which mostly shows up with frozen tables.

## Classes

A full release of classes is on the horizon in 2027\! They’re not intended to replace tables, but we hope that they can fill the same niche that metatable-based OOP occupies today. We’re still working on some rough edges (mainly some spots in the type system and reaching performance parity with tables), but you can try it out today by enabling the following two flags: `FFlagDebugLuauUserDefinedClasses` and `FFlagDebugLuauUserDefinedClassesRuntime`.   
See [the RFC](https://github.com/luau-lang/rfcs/blob/classes-mega-rfc/docs/classes-mega-rfc.md) for more.

## coroutine.finally

`coroutine.close` lets you cancel a coroutine, but until now there was no way to be notified when one finished. `coroutine.finally(co, callback)` fills that gap by registering a callback that runs when the coroutine returns, errors or is closed. The callback receives `"finished"`, `"error"` or `"cancelled"`, along with the results or the error.

Together, `coroutine.close` and `coroutine.finally` are the building blocks needed to write structured concurrency libraries, such as task groups, in userspace. Because the callback is registered on the coroutine itself, independently written libraries can observe the same coroutine without coordinating. For example, closing a parent can automatically close its child:

```lua
local parent = coroutine.create(function()
    local child = coroutine.create(function()
        coroutine.yield()
    end)

    coroutine.finally(coroutine.running(), function()
        coroutine.close(child)
    end)

    coroutine.resume(child)
    coroutine.yield()
end)

coroutine.resume(parent)
coroutine.close(parent) -- runs the callback, which closes the child
```

See the [RFC](https://rfcs.luau.org/function-coroutine-finally.html) for the full design, including the C API for embedders.

## Other language changes

* Yielding is now supported inside iterator functions, for example to iterate over the results of an IO-bound operation.  
* The `math` library has new constants: `math.nan`, `math.e`, `math.phi`, `math.sqrt2` and `math.tau`, alongside the existing `math.pi` and `math.huge`. Comparing against `math.nan` always returns `false`, so use `math.isnan` to check for it. See the [RFC](https://rfcs.luau.org/math-constants.html).  
* The `const` keyword now has syntax highlighting and autocomplete support in tools.  
* Runnable code samples from the [Luau Playground](https://play.luau.org/) are now available in the Roblox documentation, and Lute is used to validate them.

## A new RFC process

As Luau has grown, so has the number of people who want to help shape it, and this year we have been working on making the [RFC process](https://github.com/luau-lang/rfcs) clearer and more open, with a [revised process](https://github.com/luau-lang/rfcs/pull/288) with clearly defined stages that allow us to experiment with new features and gather feedback.

## Community

A big thank you to our [open source community](https://github.com/luau-lang/luau). New contributors this year included @Pyseph, @gemtool, @green-real, @xCynDev, @mrcjkb, @Aesthete, @9382, @spxnso, @ssobkowski, @protousr, @nnullcolumn and @Alexanderfem, and returning contributors such as @PhoenixWhitefire, @JohnnyMorganz, @haziscool, @5-erin and @bytexenon sent in many more. Some of the improvements above come directly from your PRs and bug reports, and we couldn't have done so much without you all :)

Happy holidays, and we're looking forward to 2027\!
