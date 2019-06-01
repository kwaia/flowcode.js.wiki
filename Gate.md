Usage: `createGate<V>(open?: boolean)`

Module: [flowcode-flow](https://www.npmjs.com/package/flowcode-flow)

Type: `Gate<V>`

Input ports:
* `all`: `{d_val: V, st_open: boolean}`
* `d_val`: `V`
* `st_open`: `boolean`

Output ports:
* `b_all`: `{d_val: V, st_open: boolean}`
* `b_d_val`: `V`
* `d_val`: `V`

Forwards input value when gate is open. Operates in either independent or joined input mode. Bounces input when gate is closed.

```typescript
import {connect} from "flowcode";
import {createGate} from "flowcode-flow";
const gate = createGate(false);
connect(gate.o.d_val, console.log);
gate.i.d_val("a"); // doesn't log 
gate.i.st_open(true);
gate.i.d_val("b"); // logs: "b"
```
