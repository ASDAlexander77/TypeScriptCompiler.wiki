# A tour of the language

TypeScript features and tslang's own extensions, each with a short program you can run. Every example
was checked with `tslang` v0.0-pre-alpha162.

> For what changed in each release, see [What's new](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/whats-new.md) in the repository: it is kept up to date with every change.

Run an example with the JIT, `tslang example.ts`, or build an executable with `tslang --emit=exe example.ts`.

## Contents

- [Object-oriented programming](#object-oriented-programming)
  - [Index signatures for classes and interfaces](#index-signatures-for-classes-and-interfaces)
  - [Accessors for object fields](#accessors-for-object-fields)
  - [Class static block](#class-static-block)
  - [Accessor keyword (static and instance)](#accessor-keyword-static-and-instance)
  - [Generic methods](#generic-methods)
- [Type system](#type-system)
  - [Cast from union types](#cast-from-union-types)
  - [Untyped functions are generic](#untyped-functions-are-generic)
  - [Native number types](#native-number-types)
  - [References (pointers)](#references-pointers)
  - [Literal types](#literal-types)
- [Modern syntax](#modern-syntax)
  - [No `main` function required](#no-main-function-required)
  - [Logical assignments](#logical-assignments)
  - [Optional tuple elements](#optional-tuple-elements)
  - [Explicit resource management (`using`)](#explicit-resource-management-using)
- [Advanced patterns](#advanced-patterns)
  - [Union types in `yield`](#union-types-in-yield)
  - [Well-known symbols](#well-known-symbols)
- [Compiling and modules](#compiling-and-modules)
  - [An executable (`--emit=exe`)](#an-executable---emitexe)
  - [Shared libraries with `import`](#shared-libraries-with-import)
  - [Loading a shared library at run time](#loading-a-shared-library-at-run-time)
  - [Debug information (`--di`)](#debug-information---di)
- [More](#more)

---

## Object-oriented programming

### Index signatures for classes and interfaces

Declare an index signature and back it with `get`/`set` methods. Interfaces may also declare property getters.

```TypeScript
class Test {
    // declare the index (get/set methods are bound to it)
    [index1: number]: string;

    get(index: number): string {
        return "index";
    }

    set(index: number, value: string) {
    }

    get val(): string {
        return "prop";
    }
}

interface ITest {
    [index1: number]: string;

    get val(): string;
}

const t = new Test();
print(t[10]);   // index

const ti: ITest = t;
print(ti[10]);  // index
print(ti.val);  // prop
```

### Accessors for object fields

```TypeScript
let obj = {
    p: 1.0,
    get value() { return this.p; },
    set value(v: number) { this.p = v; },
};

obj.value = 5;
print(obj.value); // 5
```

### Class static block

```TypeScript
class C {
    static x: number;
    static {
        C.x = 1;
    }
}

print(C.x); // 1
```

### Accessor keyword (static and instance)

```TypeScript
class Person {
    static accessor sname: string;
    accessor name = "no value";
    constructor(name: string) {
        this.name = name;
    }
}

Person.sname = "people";
print(new Person("Ann").name, Person.sname); // Ann people
```

### Generic methods

```TypeScript
class Lib {
    static max<T>(a: T, b: T): T {
        return a > b ? a : b;
    }
}

function main() {
    assert(Lib.max(10, 20) == 20);
    assert(Lib.max("a", "b") == "b");
    assert(Lib.max<number>(20, 30) == 30);
    print("done.");
}
```

---

## Type system

### Cast from union types

```TypeScript
let a: string | number = 5;
let b: string = a;
print(b); // 5
```

### Untyped functions are generic

Functions and methods declared without parameter types are generic: each call is compiled for the types it is given.

```TypeScript
class List {
    static of(...args) {
        return args;
    }

    static from(arrayLike) {
        return [...arrayLike];
    }
}

print(List.of(1, 2, 3));   // [ 1, 2, 3 ]
print(List.from("abc"));   // [ 'a', 'b', 'c' ]
```

A program's class cannot take the name of a class of the default library (`Array`, `Map`, ...): that is an error.

### Native number types

```TypeScript
// byte, short, ushort, int, uint, long, ulong, char,
// i8, i16, i32, i64, u8, u16, u32, u64, s8, s16, s32, s64,
// f16, f32, f64, f128, half, float, double, index

const s1: s8 = -1;
const s2: u16 = 2;
const s3: i32 = 3;
const s4: f64 = 1.0;
print(s1, s2, s3, s4); // -1 2 3 1
```

### References (pointers)

`Ref(x)` takes a reference (the address) of a variable or an element, and `Deref(ref)` reads the value through it.

```TypeScript
let a = [1, 2, 3];
const view: Ref<TypeOf<1>> = Ref(a[1]);
const data = Deref(view);     // 2
const data1 = Deref(view[1]); // 3: the element after it
print(data, data1);
```

> `ReferenceOf` / `LoadReference` (and the `Reference<T>` type) remain available as deprecated aliases of `Ref` / `Deref` / `Ref<T>`.

### Literal types

A variable given a literal type takes only that value; one with no type written takes any number.

```TypeScript
function main()
{
    let a: 10 = 11; // error: can't cast from literal type: '11 : si32' to '10 : si32'
    let b = 11;     // ok
    b = 10;         // ok

    print("done.");
}
```

---

## Modern syntax

### No `main` function required

Top-level statements run directly; no `main` is needed.

```TypeScript
const arr = [1, 2, 3, 4, 5];
for (const b of arr)
    print(b);
```

### Logical assignments

`??=`, `||=` and `&&=`.

```TypeScript
function foo1(f?: (a: number) => number) {
    f ??= ((a: number) => a);
    print(f(42));
}

function foo2(f?: (a: number) => number) {
    f ||= ((a: number) => a);
    print(f(42));
}

function foo3(f?: (a: number) => number) {
    f &&= ((a: number) => a);
    print(f(42));
}

function main() {
    foo1();                       // 42
    foo2();                       // 42
    foo3((a: number) => a * 2);   // 42: &&= replaced it
}
```

### Optional tuple elements

```TypeScript
function main() {
    type StaffAccount = [number, string, string, string?];

    const staff: StaffAccount[] = [
        [0, "Adankwo", "adankwo.e@"],
        [1, "Kanokwan", "kanokwan.s@"],
        [2, "Aneurin", "aneurin.s@", "Supervisor"],
    ];

    for (const v of staff) print(v[0], v[1], v[2], v[3] || "<no value>");

    assert(staff[2][3] == "Supervisor");

    print("done.");
}
```

### Explicit resource management (`using`)

A `using` declaration disposes of the resource through `Symbol.dispose` when its scope ends.

```TypeScript
function main()
{
    using file = new TempFile(".some_temp_file");
    print("done.");
}   // prints "dispose" here

class TempFile {
    #path: string;
    #handle: number;
    constructor(path: string) {
        this.#path = path;
        this.#handle = 1;
    }
    // other methods
    [Symbol.dispose]() {
        // Close the file and delete it.
        this.#handle = 0;
        print("dispose");
    }
}
```

---

## Advanced patterns

### Union types in `yield`

`yield*` can delegate to a generator that yields values of several types.

```TypeScript
function* g() {
  yield* (function* () {
    yield 1.0;
    yield 2.0;
    yield "3.0";
    yield 4.0;
  })();
}

function main() {
    for (const x of g())
        if (typeof x == "string")
            print("string: ", x);
        else if (typeof x == "number")
            print("number: ", x);
}
```

### Well-known symbols

**`Symbol.toPrimitive`**

```TypeScript
const object1 = {

    [Symbol.toPrimitive](hint: string) : string | number | boolean {
        if (hint === "number") {
            return 10;
        }
        if (hint === "string") {
            return "hello";
        }
        return true;
    }

};

print(+object1);      // 10      hint is "number"
print(`${object1}`);  // hello   hint is "string"
print(object1 + "");  // true    hint is "default"
```

**`Symbol.iterator`**

```TypeScript
class Countdown {
    constructor(private n: number) {}
    next() {
        if (this.n > 0) return { done: false, value: this.n-- };
        return { done: true, value: 0 };
    }
    [Symbol.iterator]() {
        return this;
    }
}

function main() {
    for (const v of new Countdown(3)) print(v); // 3 2 1
}
```

---

## Compiling and modules

### An executable (`--emit=exe`)

```cmd
tslang --opt --emit=exe <file>.ts
```

On Linux add `--relocation-model=pic`. More in [Running and compiling programs](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/running.md).

### Shared libraries with `import`

Export functions from a shared library and import them by path. The path can point to a `.ts` source file, or to a
library built with `tslang --emit=dll shared_lib.ts`, which writes `shared_lib.dll` (`.so` on Linux) and
`shared_lib.d.ts`, its declarations: keep the two together.

`shared_lib.ts`, the shared library:

```TypeScript
export function test1()
{
    print("Hello World!");
}
```

Using it:

```TypeScript
// './shared_lib' is shared_lib.ts, or shared_lib.dll with its shared_lib.d.ts
import './shared_lib'

function main()
{
    test1();
}
```

### Loading a shared library at run time

An exported function's name in the library carries its module's name. Mark it `@dllexport` to export it under its
plain name, so that it can be found by that name:

```TypeScript
@dllexport
export function test1()
{
    print("Hello World!");
}
```

```TypeScript
function LoadFunction(dllName: string, funcName: string)
{
    LoadLibraryPermanently(dllName);
    return SearchForAddressOfSymbol(funcName);
}

let test1: () => void = LoadFunction("./shared_lib.dll", "test1");

function main()
{
    test1();
}
```

> Build it with `--emit=exe`: under the JIT, what the library prints is lost for now ([#1997](https://github.com/ASDAlexander77/TypeScriptCompiler/issues/1997)).

### Debug information (`--di`)

```cmd
tslang --opt_level=0 --di --emit=obj <file>.ts
```

Debugging JIT code with GDB, and in Visual Studio Code, is in [Running and compiling programs](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/docs/running.md).

---

## More

The [documentation in the repository](https://github.com/ASDAlexander77/TypeScriptCompiler/blob/main/README.md#documentation)
covers memory models (`gc`, `rc`, `own`), GPU kernels, NPU graphs, WebAssembly, Android, C and C++ bindings, JSX and more.
