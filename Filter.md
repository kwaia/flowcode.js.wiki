Usage: `createFilter<V>(cb: (value: V, tag?: Tag) => boolean)`

Module: [flowcode-fp](https://www.npmjs.com/package/flowcode-fp)

Type: `Filter<V>`

Input ports:
* `d_val`: `V`

Output ports:
* `d_val`: `V`

Filters input values according to a filter callback.

```typescript
import {connect} from "flowcode";
import {createFilter} from "flowcode-fp";
const filter = createFilter(next => next > 5);
connect(filter.o.d_val, console.log);
filter.i.d_val(3); // doesn't log
filter.i.d_val(5); // doesn't log
filter.i.d_val(8); // logs: 8
```
