Usage: `createReducer<I, O>(cb: (curr: O, next: I, tag?: Tag) => O, initial?: O)`

Module: [flowcode-fp](https://www.npmjs.com/package/flowcode-fp)

Type: `Reducer<I, O>`

Input ports:
* `all`: `{d_val: I, ev_res: boolean}`
* `d_val`: `I`
* `ev_res`: `boolean`

Output ports:
* `d_val`: `O`

Aggregates input values between reset signals, according to an aggregator (reduce) callback. Operates in either independent or joined mode.

```typescript
import {connect} from "flowcode";
import {createReducer} from "flowcode-fp";
const reducer = createReducer((curr, next) => curr + next);
connect(reducer.o.d_val, console.log);
reducer.i.d_val(2);
reducer.i.d_val(3);
reducer.i.d_val(4);
reducer.i.ev_res(true); // logs: 9
```
