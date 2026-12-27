---
title: Choosing a function
description: Which function to use for a property, a constant, an accessor or a prototype, and the default options.
sources:
  - src/index.ts
---

# Choosing a function

| You want                             | On an object                                        | On a class prototype                                                  |
| ------------------------------------ | --------------------------------------------------- | --------------------------------------------------------------------- |
| A value that can change              | [`defineProperty`](./api.md#defineproperty)         | [`definePrototypeProperty`](./api.md#defineprototypeproperty)         |
| A value that never changes           | [`defineConstant`](./api.md#defineconstant)         | [`definePrototypeConstant`](./api.md#defineprototypeconstant)         |
| A value computed at each read        | [`defineGetter`](./api.md#definegetter)             | [`definePrototypeGetter`](./api.md#defineprototypegetter)             |
| Code that runs at each assignment    | [`defineSetter`](./api.md#definesetter)             | [`definePrototypeSetter`](./api.md#defineprototypesetter)             |
| A value computed once, at first read | [`defineLazyProperty`](./api.md#definelazyproperty) | [`definePrototypeLazyProperty`](./api.md#defineprototypelazyproperty) |
| The same, then constant              | [`defineLazyConstant`](./api.md#definelazyconstant) | [`definePrototypeLazyConstant`](./api.md#defineprototypelazyconstant) |
| Several values that can change       | [`defineProperties`](./api.md#defineproperties)     |                                                                       |
| Several values that never change     | [`defineConstants`](./api.md#defineconstants)       |                                                                       |

The functions on an object return that object. The `definePrototype*` functions take the class, not its prototype, and return the class.

## Options and defaults

| Functions                                                                         | `writable`     | `configurable` | `enumerable` |
| --------------------------------------------------------------------------------- | -------------- | -------------- | ------------ |
| `defineProperty`, `defineProperties`, `defineLazyProperty` and prototype variants | `true`         | `true`         | `false`      |
| `defineConstant`, `defineConstants`, `defineLazyConstant` and prototype variants  | always `false` | always `false` | `false`      |
| `defineGetter`, `defineSetter` and prototype variants                             | not applicable | `true`         | `false`      |

- `writable`: the value can be changed by assignment.
- `configurable`: the property can be deleted or defined again.
- `enumerable`: the property is listed by `Object.keys`, object spread and `JSON.stringify`.

These defaults also apply when the property already exists. `Object.defineProperty` keeps the current flags of an existing property, this library does not:

```ts
import { defineProperty } from "object-properties";

const user = { name: "Ada" };
defineProperty(user, "name", "Grace");

console.log(user.name); // "Grace"
console.log(Object.keys(user)); // []
```

## Property or constant

Assigning to a constant throws a `TypeError` in strict mode, which includes every ES module. In a sloppy mode script the assignment is ignored. Deleting it or defining it again with another value throws too.

```ts
import { defineConstants } from "object-properties";

const limits = defineConstants({}, { retries: 3, hosts: ["a.example"] });

limits.hosts.push("b.example");
console.log(limits.hosts.length); // 2
```

As shown, only the property is constant: an object it holds can still be mutated.

For a property that is read-only but can be deleted or defined again, use `defineProperty` with `{ writable: false }`.

## Getter and setter

`this` is the object the property is read from or assigned on. Use a `function`: an arrow function does not receive it.

Define both on the same property to get a read-write accessor. The first call must not set `configurable: false`.

```ts
import { defineGetter, defineSetter } from "object-properties";

interface Temperature {
  celsius: number;
  fahrenheit: number;
}

const temperature = { celsius: 20 } as Temperature;

defineGetter(temperature, "fahrenheit", function (this: Temperature) {
  return this.celsius * 1.8 + 32;
});
defineSetter(
  temperature,
  "fahrenheit",
  function (this: Temperature, value: number) {
    this.celsius = (value - 32) / 1.8;
  },
);

temperature.fahrenheit = 212;
console.log(temperature.celsius); // 100
```

With only a getter, assigning throws a `TypeError` in strict mode. With only a setter, reading gives `undefined`.

## Prototype variants

The property is defined once on the prototype and shared by all instances, existing ones included. An object or an array is therefore the same one everywhere. To give each instance its own, use [`definePrototypeLazyProperty`](./lazy.md#on-a-prototype).

Assigning to a `definePrototypeProperty` property on an instance creates an ordinary enumerable property on that instance and leaves the prototype unchanged. Assigning to a `definePrototypeConstant` property on an instance throws in strict mode.

```ts
import { definePrototypeProperty } from "object-properties";

class Job {
  declare priority: number;
}
definePrototypeProperty(Job, "priority", 1);

const urgent = new Job();
urgent.priority = 10;

console.log(new Job().priority); // 1
console.log(Object.keys(urgent)); // ["priority"]
```

The `declare` keyword is required: see [TypeScript](./typescript.md#classes).

## Several at once

`defineProperties` and `defineConstants` take **values**, where `Object.defineProperties` takes descriptors. The options apply to all of them.

```ts
import { defineProperties } from "object-properties";

const request: { method: string; retries: number } = defineProperties(
  {},
  { method: "GET", retries: 0 },
  { enumerable: true },
);

console.log(request); // { method: "GET", retries: 0 }
```

Only enumerable string keys are read, so symbol keys are skipped. A getter in the values is called once and its result is stored.
