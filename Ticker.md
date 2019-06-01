Usage: `createTicker<V>(ms: number)`

Module: [flowcode-time](https://www.npmjs.com/package/flowcode-time)

Type: `Ticker<V>`

Input ports:
* `st_ticking`: `boolean`

Output ports:
* `ev_tick`: `any`

Emits a signal at predefined intervals when ticking.

```typescript
import {connect} from "flowcode";
import {createTicker} from "flowcode-time";
const delayer = createTicker(1000);
connect(delayer.o.ev_tick, console.log);
delayer.i.st_ticking(true);   // logs at 1 second intervals: "a"
delayer.i.st_ticking(false);  // logging stops
```
