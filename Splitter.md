Usage: `createSplitter<T>(fields: Array<keyof T>)`

Module: [flowcode-flow](https://www.npmjs.com/package/flowcode-flow)

Type: `Splitter<T>`

Input ports:
* `all`: `T` (user defined)

Output ports: `T` (user defined)

Splits input into its properties and emits the split value on independent output ports.

```typescript
import {connect} from "flowcode";
import {createSplitter} from "flowcode-flow";
const splitter = createSplitter(["foo", "bar"]);
connect(splitter.o.foo, console.log);
connect(splitter.o.bar, console.log);
splitter.i.all({foo: "a", bar: "b"}); // logs: "a", "b"
```
