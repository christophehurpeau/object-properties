> For AI agents: the complete documentation index is available at https://christophehurpeau.github.io/object-properties/llms.txt, the full documentation bundle is available at https://christophehurpeau.github.io/object-properties/llms-full.txt.

# TypeScript

The result of each function has the type of the target with the properties defined. The variable or the class passed keeps its own type.

## Objects

Use the result. Constants and getters are read-only:

```ts
import { defineConstants } from "object-properties";

const config = defineConstants({ env: "test" }, { retries: 3 });

const retries: number = config.retries;
console.log(config.env, retries); // "test" 3
```

To define properties one after the other on the same variable, cast the target first. The compiler does not check that the properties defined match the type.

```ts
import { defineConstant, defineProperty } from "object-properties";

interface User {
  name: string;
  token: string;
  readonly id: number;
}

const user = { name: "Ada" } as User;
defineProperty(user, "token", "secret");
defineConstant(user, "id", 1);

console.log(user.token, user.id); // "secret" 1
```

The value of a setter has the type of the parameter of the setter, or `any` when it has none.

## Classes

The `definePrototype*` functions only add the property to the type of `prototype`. For the instances, declare the property in the class with `declare`, so that the class only describes it.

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
