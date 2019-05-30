What makes [function graphs](Key-Concepts#function-graph) so compelling is how naturally the lend themselves to separation of concerns, composition, and reuse. A number of interconnected nodes might be used as a single node, provided that this (composite) node defines its own input and output ports for all incoming and outgoing traffic.

Implementing composite nodes is fairly simple with a factory function, in 3 steps:

1. Creating child nodes
2. Connecting child nodes
3. Exposing relevant ports as own ports

```typescript
import {connect} from "flowcode";
function createComposite() {
    // step #1 
    const forwarder1 = createForwarder();
    const forwarder2 = createForwarder();

    // step #2    
    connect(forwarder1.o.d_out, forwarder2.i.d_in);

    // step #3
    return {
        i: {d_in: forwarder1.i.d_in},
        o: {d_out: forwarder2.o.d_out}
    };
}
``` 
