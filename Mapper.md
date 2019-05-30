Usage: `createMapper<I, O>(cb: (value: I, tag?: Tag) => O)`

Module: [flowcode-fp](https://www.npmjs.com/package/flowcode-fp)

Type: `Mapper<I, O>`

Input ports:
* `d_val`: `I`

Output ports:
* `d_val`: `O`

Maps input value according to mapper callback.

```typescript
import {connect} from "flowcode";
import {createMapper} from "flowcode-fp";
const mapper = createMapper(next => 2 * next);
connect(mapper.o.d_val, console.log);
mapper.i.d_val(5); // logs: 10
```
