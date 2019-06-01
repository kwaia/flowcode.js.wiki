Most nodes have a fixed number of ports. Some nodes however, like flow control nodes such as [[Splitter]], [[Syncer]], and [[Merger]], get their port names as arguments. Composite nodes inherit ports from its components. In these cases, it's important to avoid port collision, which, due to the flat structure of ports, is up to naming conventions.

> FlowCode extensions prefix port names based on their purpose.

* **"d_"**: Receive or send data. Anything that qualifies as payload fall into this category.
* **"st_"**: Receive or send state variables. If a node maintains state, its changed values should be communicated ports named like this.
* **"a_"**: Receive actions. If the node maintains a state, it is changed through ports anemd like this.
* **"ev_"**: Send events. Events signal some change about the node, that is not tied to state.
* **"err_"**: Sends error event. Separate from "ev_" for clarity.
* **"b_"**: Sends bounced inputs. Prefix is followed by the name of the input port it bounces. Eg. "b_d_val".

```typescript
import {createGate} from "flowcode-flow";
const gate = createGate();
gate.i.st_open(true);
```
