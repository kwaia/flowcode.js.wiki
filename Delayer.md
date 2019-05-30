Usage: `createDelayer<V>(ms: number)`

Module: [flowcode-time](https://www.npmjs.com/package/flowcode-time)

Type: `Delayer<V>`

Input ports:
* `d_val`: `V`

Output ports:
* `d_val`: `V`

Forwards input value with the specified delay.

```typescript
import {connect} from "flowcode";
import {createDelayer} from "flowcode-time";
const delayer = createDelayer(1000);
connect(delayer.o.d_val, console.log);
delayer.i.d_val("a"); // logs after 1 second: "a"
```
