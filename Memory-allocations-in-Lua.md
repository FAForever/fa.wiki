# Memory allocations in Lua

Everything written in this article completely depends on your Lua environment. This article is specifically written for the Lua environment of Supreme Commander: Forged Alliance. We'll assume that you have basic knowledge of how Lua works internally. If you feel you lack this knowledge then I can highly recommend to scan the paper [The Implementation of Lua 5.0](http://www.lua.org/doc/jucs05.pdf) and to carefully read the fourth chapter about tables.

## Prerequisites

Before you continue it is important to understand that you should only try and optimize your code if it (at a minimum) meets the following conditions:

- Functional: you can't optimize code that either doesn't exist, or code that is incomplete. Any attempt at optimizing before the code is function is premature.
- Be able to test changes: you'll introduce significant changes to your code in order to optimize it. This will introduce bugs. It is therefore vital to be able to continuously test your changes as you progress. 
- Be able to profile: no matter how good you (think you) are, if you can't measure it then you're blind. And if you're blind then you may be spending a lot of time on something that is irrelevant. 

And on top of that, have a rough understanding of what it is that you're working with. That is required to make decisions on what to tackle next and whether it makes sense to continue. That is what this article will help you with.

## Navigational mesh

For this article we'll use the [navigational mesh](https://github.com/FAForever/fa/blob/deploy/fafdevelop/lua/sim/NavGenerator.lua) as an example. It matches the prerequisites:

- The navigational mesh is fully functional
- The navigational mesh can be tested: the setup is done in such a way that changes are applied immediately and the only thing you need to do is press the generate button in the debug UI to re-generate it using the latest code changes. Various data is gathered and shown in the UI that we can use to confirm we did not change the behavior
- The navigational mesh can be profiled: we can measure the time it takes to generate the navigational mesh and using [ToBytes](https://github.com/FAForever/fa/blob/deploy/fafdevelop/lua/system/utils.lua#L28) we can get a good approximation of the number of bytes that are allocated by the data structure. Note that the former is not deterministic due to the CPU scheduler, but the latter is

We'll specifically follow the steps of pull request [#4536](https://github.com/FAForever/fa/pull/4536). The navigational mesh is a graph. The graph consists of leaves and nodes. Each leaf is constructed like any other leaf. Each node is constructed like any other node. To encompass the entire map the navigational mesh requires (tens of) thousands of nodes and leaves. With that in mind, any change we make is amplified by (tens of) thousands of times.

## Tables
