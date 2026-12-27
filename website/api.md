---
title: API reference
description: Every export of object-properties, with its signature, defaults and an example.
sources:
  - src/index.ts
---

# API reference

`T` is the type of the target or class, `V` the type of the value, `P` the type of the object of values. Every function changes its target in place and returns it. The `definePrototype*` functions change `Class.prototype` and return `Class`. Return types are explained in [TypeScript](./typescript.md).

All options are optional booleans. The defaults given are those of the resulting property descriptor.

## On an object

### defineProperty

`defineProperty(target: T, property: string, value: V, options?: DefinePropertyOptions): Record<property, V> & T`

Defines a value. Defaults: `writable: true`, `configurable: true`, `enumerable: false`.

```ts
import { defineProperty } from "object-properties";

const user = defineProperty({ name: "Ada" }, "token", "secret");

console.log(user.token); // "secret"
console.log(Object.keys(user)); // ["name"]
```

### defineConstant

`defineConstant(target: T, property: string, value: V, options?: EnumerableOptions): Readonly<Record<property, V>> & T`

Defines a value that cannot be assigned, deleted or changed. Always `writable: false` and `configurable: false`. Default: `enumerable: false`.

```ts
import { defineConstant } from "object-properties";

const circle = defineConstant({ radius: 2 }, "sides", 0);

console.log(circle.sides); // 0
```

### defineGetter

`defineGetter(target: T, property: string, getter: Getter<V>, options?: ConfigurableEnumerableOptions): Readonly<Record<property, V>> & T`

Defines a getter, called at each read with the object as `this`. Defaults: `configurable: true`, `enumerable: false`.

```ts
import { defineGetter } from "object-properties";

const names = { first: "Ada", last: "Lovelace" };
const person = defineGetter(names, "full", function (this: typeof names) {
  return `${this.first} ${this.last}`;
});

console.log(person.full); // "Ada Lovelace"
```

### defineSetter

`defineSetter(target: T, property: string, setter: Setter<V, unknown>, options?: ConfigurableEnumerableOptions): Partial<Record<property, V>> & T`

Defines a setter, called at each assignment with the object as `this`. Its return value is ignored. Defaults: `configurable: true`, `enumerable: false`.

```ts
import { defineSetter } from "object-properties";

const values = { age: 0 };
const person = defineSetter(
  values,
  "ageInput",
  function (this: typeof values, input: string) {
    this.age = Number(input);
  },
);

person.ageInput = "36";
console.log(person.age); // 36
```

### defineLazyProperty

`defineLazyProperty(target: T, property: string, callback: LazyCallback<V>, options?: DefinePropertyOptions): Record<property, V> & T`

Defines a value computed on first read, with the object as `this`. Defaults after the first read: `writable: true`, `configurable: true`, `enumerable: false`. Before it, the property is a getter with `configurable: true` whatever the options, and assigning to it throws in strict mode. See [Lazy values](./lazy.md).

```ts
import { defineLazyProperty } from "object-properties";

const task = defineLazyProperty({}, "startedAt", () => Date.now());

console.log(task.startedAt === task.startedAt); // true
```

### defineLazyConstant

`defineLazyConstant(target: T, property: string, callback: LazyCallback<V>, options?: EnumerableOptions): Readonly<Record<property, V>> & T`

Same as `defineLazyProperty`, but the value stored on first read is a constant: always `writable: false` and `configurable: false`. Default: `enumerable: false`.

```ts
import { defineLazyConstant } from "object-properties";

const request = defineLazyConstant({}, "id", () => crypto.randomUUID());

console.log(request.id === request.id); // true
```

### defineProperties

`defineProperties(target: T, properties?: P, options?: DefinePropertyOptions): P & T`

Defines each value of `properties` with the same options. The values are plain values, not descriptors. Does nothing without `properties`. Defaults: `writable: true`, `configurable: true`, `enumerable: false`.

```ts
import { defineProperties } from "object-properties";

const user = defineProperties({ name: "Ada" }, { token: "secret", visits: 0 });

user.visits += 1;
console.log(user.visits); // 1
```

### defineConstants

`defineConstants(target: T, properties?: P, options?: EnumerableOptions): Readonly<P> & T`

Same as `defineProperties` for constants: always `writable: false` and `configurable: false`. Default: `enumerable: false`.

```ts
import { defineConstants } from "object-properties";

const limits = defineConstants({}, { retries: 3, timeout: 5000 });

console.log(limits.retries); // 3
```

## On a class prototype

Each function has the options and defaults of its counterpart above. `Class` is any value with a `prototype`.

### definePrototypeProperty

`definePrototypeProperty(Class: T, property: string, value: V, options?: DefinePropertyOptions): T & { prototype: Record<property, V> }`

Defaults: `writable: true`, `configurable: true`, `enumerable: false`. The value is shared by all instances.

```ts
import { definePrototypeProperty } from "object-properties";

class Job {
  declare priority: number;
}
definePrototypeProperty(Job, "priority", 1);

console.log(new Job().priority); // 1
```

### definePrototypeConstant

`definePrototypeConstant(Class: T, property: string, value: V, options?: EnumerableOptions): T & { prototype: Readonly<Record<property, V>> }`

Always `writable: false` and `configurable: false`. Default: `enumerable: false`.

```ts
import { definePrototypeConstant } from "object-properties";

class Password {
  declare readonly minLength: number;
}
definePrototypeConstant(Password, "minLength", 12);

console.log(new Password().minLength); // 12
```

### definePrototypeGetter

`definePrototypeGetter(Class: T, property: string, getter: Getter<V>, options?: ConfigurableEnumerableOptions): T & { prototype: Readonly<Record<property, V>> }`

Defaults: `configurable: true`, `enumerable: false`. `this` is the instance.

```ts
import { definePrototypeGetter } from "object-properties";

class Basket {
  items = ["apple", "pear"];
  declare readonly size: number;
}
definePrototypeGetter(Basket, "size", function (this: Basket) {
  return this.items.length;
});

console.log(new Basket().size); // 2
```

### definePrototypeSetter

`definePrototypeSetter(Class: T, property: string, setter: Setter<V, unknown>, options?: ConfigurableEnumerableOptions): T & { prototype: Partial<Record<property, V>> }`

Defaults: `configurable: true`, `enumerable: false`. `this` is the instance.

```ts
import { definePrototypeSetter } from "object-properties";

class Volume {
  level = 0;
  declare percent: number;
}
definePrototypeSetter(
  Volume,
  "percent",
  function (this: Volume, value: number) {
    this.level = value / 100;
  },
);

const volume = new Volume();
volume.percent = 50;
console.log(volume.level); // 0.5
```

### definePrototypeLazyProperty

`definePrototypeLazyProperty(Class: T, property: string, callback: LazyCallback<V>, options?: DefinePropertyOptions): T & { prototype: Record<property, V> }`

Computed once per instance, with the instance as `this`, and stored on the instance. Defaults after the first read: `writable: true`, `configurable: true`, `enumerable: false`.

```ts
import { definePrototypeLazyProperty } from "object-properties";

class Post {
  declare tags: string[];
}
definePrototypeLazyProperty(Post, "tags", (): string[] => []);

console.log(new Post().tags === new Post().tags); // false
```

### definePrototypeLazyConstant

`definePrototypeLazyConstant(Class: T, property: string, callback: LazyCallback<V>, options?: EnumerableOptions): T & { prototype: Readonly<Record<property, V>> }`

Same as `definePrototypeLazyProperty`, but the value stored on the instance is always `writable: false` and `configurable: false`. Default: `enumerable: false`.

```ts
import { definePrototypeLazyConstant } from "object-properties";

class Page {
  path = "/docs";
  declare readonly url: URL;
}
definePrototypeLazyConstant(Page, "url", function (this: Page) {
  return new URL(this.path, "https://example.com");
});

console.log(new Page().url.href); // "https://example.com/docs"
```

## Types

| Type                            | Definition                                                             |
| ------------------------------- | ---------------------------------------------------------------------- |
| `DefinePropertyOptions`         | `{ configurable?: boolean; enumerable?: boolean; writable?: boolean }` |
| `ConfigurableEnumerableOptions` | `{ configurable?: boolean; enumerable?: boolean }`                     |
| `EnumerableOptions`             | `{ enumerable?: boolean }`                                             |
| `Getter<V>`                     | `() => V`                                                              |
| `Setter<T, V>`                  | `(value: T) => V`                                                      |
| `LazyCallback<V>`               | `() => V`                                                              |
