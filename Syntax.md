## Reserved Keywords

Initial release of Walt has very few keywords.

* `let`, `const`, `type` - Declarations
* `import`, `export` - Imports and exports
* `function`, `return` - Functions and return statements
* `i32`, `i64`, `f32`, `f64` - Built in types
* `void` - is a custom label used to indicate functions which return nothing (because it's easy to parse). It's compiled out of the final binary.
* `module` - reserved for :unicorn: future features
* `memory`, 'Memory' - reserved for memory declarations and operations

All s-expression-syntax words are reserved and can be written directly into `.walt` scripts. 🦄 

## Syntax

Initial grammar definition is provided in [Compiler Internals](https://github.com/ballercat/walt/wiki/Compiler-Internals).

### Statements and Expressions

WAlt splits its syntax into statements and expressions (like JavaScript).

### Comments

WAlt will support C99 style comments. Inline comments are supported currently ('//') but not comment blocks
(`/* */`).

### Functions

Everything in WAlt as in WebAssembly must have a Type. Function are no exception to the rule. When a function is declared it's type is hoisted by the compiler behind the scenes. A function type is a list of parameters and a result type.

:unicorn: Currently a custom function type syntax is not implemented, but is required in order to use custom-function imports.
```javascript
import { log: Log } from 'console';
type Log = (i32) => void
```
:unicorn: **Arrow Functions**. _Might be implemented._

### Function imports and pointers

It is possible to import custom functions and use wasm functions as callbacks.

```javascript
import { log: Log } from 'env';
import { setTimeout: Later } from 'env';

type Log = (i32) => void;
type Later = (Function, i32) => void;

function echo(): void {
  log(42);
}

export function echoLater(x: i32): void {
  setTimeout(echo, 200);
}
```

* Compiling the above example will require a `WebAssembly.Table` import to be provided in the imports object.

Keep in mind that the `Function` parameter is encoded into a `i32` table index. This means that the `setTimeout` function
must be a wrapper which can get the _real_ wasm function pointer from table object. Like so:

```javascript
{
  setTimeout: (tableIndex, timeout) => {
    const pointer = tableInstance.get(tableIndex);
    setTimeout(pointer, timeout);
  }
}
```

### Arrays, Object, Memory

Simple rules about objects and arrays.

* Both arrays and objects are stored in the heap, NOT on the stack
* WAlt has no built in memory functions like `new` or `delete`
* There is no _special_ syntax for pointers, regular 32-bit address integers are used
* Every object and array must be initialized with an address.
* Every custom object must have a corresponding type definition
* Object Type definitions are _not_ present in any way in the final binary output. They are used as compiler hints.
* `type` keyword is used to create a new user-type. Types can be object or function types.
* Dynamic keys are not allow/will not work.
* _Except_ for arrays, which currently have no out-of-bounds checks.
* Arrays of custom types are _not yet_ supported
* WAlt **does not implicitly import Memory**, memory must be manually imported OR declared before any memory operations can be used.

Mainly these makes it easier to write a compiler for WAlt. Interop between JavaScript and WAlt becomes
simpler as well and the "syntax sugar" is kept to a minimum on top of the existing WebAssembly functionality.

Before using arrays or objects memory must be declared
```javascript
const memory: Memory = { 'initial': 0 };
```

Array example:

```javascript
// Unlike objects arrays do not require custom types and can be declared in-place
const intArr: i32[] = 0;

// There are no static array sizes and they can be read/written to at any index
intArr[0] = 2;
// Keep in mind that out-of-bounds memory access will result in a runtime error
intArr[255] = 10;
```

Object example:

```javascript
// Object types are js-like objects with key value pairs of object properties
// and corresponding built-in basic types (i32, f32, i64, f64)
type FooType = { 'foo': i32 };

// Objects must be initialized with an address
// NOTE: WAlt runtime will _not_ perform any safety checks on this address
const foo: FooType = 0;

// Property lookups are performed as string subscripts
foo['foo'] = 200;

// Because objects are compiled down to a single integer address, they can be freely
// passed around to other functions or put into other objects
someOtherFunction(foo); // (i32) => void
```

### Module

Every WAlt file is compiled into a stand alone module. `module` is a reserved keyword

### Importing WAlt from JavaScript

With an implemented loader it will be possible to pipe the output to `wasm-loader` allowing for code like this:

```javascript
import makeCounter from './counter'; // <-- a .walt file

makeCounter() // returns a Promise
  .then(result => {
    console.log(result.exports.counter()); // 0, 1, 2, 3 etc.,
  });
```

