FlowCode
--------

FlowCode is a 

The *function graph* is a directed, acyclic 'network of functions', in which small bundles of functions (nodes) pass data to other bundles of functions through connections established between them.

Function graphs bear resemblance to [flow-based programming](https://en.wikipedia.org/wiki/Flow-based_programming) (FBP) to the extent that we focus on data flow rather than control flow, named ports, and asynchronicity, but differs re. data lifecycle and ownership.

Ports
-----

Functions in such bundles are referred to as *input ports* of the node. Apart from input ports, the node also has a set of slots, referenced as *output ports*, each of which may have an arbitrary number of functions assigned to them.

> A function graph node has no other responsibility than to receive inputs through its input ports, process them, and eventually emit results through its output ports. 

Connections are established by assigning input ports to output ports.

> As input ports are plain JavaScript functions, input ports may be passed around as functions, and regular functions, like `console.log`, connected to outputs of nodes.

Tags
----

FlowCode allows impulses rippling through the graph to be marked with a unique *tag*, so they can be identified and [synchronized](Syncer) when necessary. Every input port takes `tag` as an optional second argument.

```typescript
node.i.d_val("foo", "1")
```

Custom nodes are responsible for either preserving or changing the input tag, or specifying an entirely new tag. 

> It's good practice to always supply a tag, even when the application does not require it at the moment. 
