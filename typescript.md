> For AI agents: the complete documentation index is available at https://christophehurpeau.github.io/object-properties/llms.txt, the full documentation bundle is available at https://christophehurpeau.github.io/object-properties/llms-full.txt.

# TypeScript

Defining a property does not change the type of the variable or the class passed, and every function except `defineConstants` returns `any`. Declare the resulting type yourself.

## Objects

Annotate the result, or cast the target before defining its properties. The compiler does not check that the properties defined match the type.

```ts
import { defineProperty } from "object-properties";

interface User {
  name: string;
  token: string;
}

const user: User = defineProperty({ name: "Ada" }, "token", "secret");

console.log(user.token); // "secret"
```

`defineConstants` infers its result, with read-only properties:

```ts
import { defineConstants } from "object-properties";

const config = defineConstants({ env: "test" }, { retries: 3 });

const retries: number = config.retries;
console.log(config.env, retries); // "test" 3
```

## Classes

Declare the property in the class with `declare`, so that the class only describes it.

```ts
import { definePrototypeGetter } from "object-properties";

class Rectangle {
  width: number;
  height: number;
  declare readonly area: number;

  constructor(width: number, height: number) {
    this.width = width;
    this.height = height;
  }
}
definePrototypeGetter(Rectangle, "area", function (this: Rectangle) {
  return this.width * this.height;
});

console.log(new Rectangle(5, 3).area); // 15
```

Without `declare`, `area` is a class field: with an ES2022 or later target it is created on each instance with the value `undefined` and hides the prototype property.

## `this` in callbacks

Getters, setters and lazy callbacks receive the object as `this`, but its type is not inferred. Annotate it as above: `function (this: Rectangle) { ... }`.

## Property names

The types accept string names only, not symbols.
