---
name: object-properties
description: "Define non-enumerable properties, constants, getters, setters and values computed on first read with object-properties, on an object or a class prototype, instead of writing Object.defineProperty descriptors. Load when hiding a property from Object.keys, spread or JSON.stringify, making a property read-only, adding a computed or cached (memoized) property to an object or to every instance of a class, or when the code imports object-properties."
sources:
  - src/index.ts
---

# object-properties

On an object: `defineProperty`, `defineConstant`, `defineGetter`, `defineSetter`, `defineLazyProperty`, `defineLazyConstant`, `defineProperties`, `defineConstants`.
On a class: `definePrototypeProperty`, `definePrototypeConstant`, `definePrototypeGetter`, `definePrototypeSetter`, `definePrototypeLazyProperty`, `definePrototypeLazyConstant`. Pass the class, not its prototype.

```ts
import {
  defineConstant,
  defineProperty,
  definePrototypeLazyConstant,
} from "object-properties";

interface Session {
  user: string;
  token: string;
  readonly id: number;
}

const session = { user: "Ada" } as Session;
defineProperty(session, "token", "secret"); // not in JSON.stringify(session)
defineConstant(session, "id", 1, { enumerable: true });

class Page {
  path = "/docs";
  declare readonly url: URL;
}
// computed once per instance, on first read
definePrototypeLazyConstant(Page, "url", function (this: Page) {
  return new URL(this.path, "https://example.com");
});
```

In code you own, a plain class `get` accessor or field is enough when the value needs neither caching nor hiding.

## Rules

- Everything is non-enumerable by default. Pass `{ enumerable: true }` for a property that must be serialized, spread or listed. This also applies to an existing property: `defineProperty(user, "name", "Grace")` removes `name` from `Object.keys(user)`.
- `writable` and `configurable` default to `true`, except for constants where both are always `false`. A constant is shallow: the object it holds stays mutable.
- Assigning to a constant or a getter-only property throws in ES modules. It is not ignored.
- All functions except `defineConstants` return `any`, and the variable passed keeps its type. Declare the type: a cast target or an annotated result for an object, a `declare` field for a class.
- Use `function (this: Type) {}` when a getter, setter or lazy callback needs the object. `this` is not inferred.
- A lazy callback that throws is called again at the next read. An `async` one keeps its promise, also when rejected.
- Read a lazy property before `Object.freeze`, otherwise its first read throws.

## Common mistakes

### CRITICAL: class field without `declare`

The field is created on each instance as `undefined` and hides the prototype property.

```ts
import { definePrototypeConstant } from "object-properties";

// Wrong: new WrongPassword().minLength is undefined
class WrongPassword {
  readonly minLength!: number;
}
definePrototypeConstant(WrongPassword, "minLength", 12);

// Correct
class Password {
  declare readonly minLength: number;
}
definePrototypeConstant(Password, "minLength", 12);
```

### HIGH: assigning a lazy property before reading it

Until the first read there is only a getter, so the assignment throws, even with `defineLazyProperty`.

```ts
import { defineLazyProperty, defineProperty } from "object-properties";

const options = {} as { locale: string };
defineLazyProperty(options, "locale", () => navigator.language);

// Wrong: throws a TypeError
options.locale = "fr";

// Correct
defineProperty(options, "locale", "fr");
```

### HIGH: passing descriptors to `defineProperties`

It takes values, unlike `Object.defineProperties`. The options are the third argument.

```ts
import { defineProperties } from "object-properties";

// Wrong: retries is the object { value: 3 }
defineProperties({}, { retries: { value: 3, writable: false } });

// Correct
defineProperties({}, { retries: 3 }, { writable: false });
```

### HIGH: an object or array shared through the prototype

```ts
import {
  definePrototypeLazyProperty,
  definePrototypeProperty,
} from "object-properties";

class Post {
  declare tags: string[];
}

// Wrong: every instance pushes to the same array
definePrototypeProperty(Post, "tags", []);

// Correct: one array per instance
definePrototypeLazyProperty(Post, "tags", (): string[] => []);
```
