---
title: object-properties
description: What object-properties is for, how to install it, and a first example.
sources:
  - src/index.ts
---

# object-properties

Shortcuts to `Object.defineProperty` and `Object.defineProperties`: non-enumerable properties, constants, getters, setters and values computed on first read, on an object or on a class prototype.

## Install

```sh
npm install object-properties
```

The package is ESM only and has no dependencies.

## Example

```ts
import { defineConstant, defineProperty } from "object-properties";

interface Session {
  user: string;
  token: string;
  readonly id: number;
}

const session = { user: "Ada" } as Session;

defineProperty(session, "token", "secret");
defineConstant(session, "id", 1, { enumerable: true });

console.log(session.token); // "secret"
console.log(JSON.stringify(session)); // {"user":"Ada","id":1}
```

Properties are **not enumerable by default**: they are skipped by `Object.keys`, object spread and `JSON.stringify`. Pass `{ enumerable: true }` to list them.

The same `defineProperty` call without the library:

```ts
const session = { user: "Ada" };

Object.defineProperty(session, "token", {
  value: "secret",
  writable: true,
  configurable: true,
  enumerable: false,
});
```

## Next

- [Choosing a function](./choosing.md): property or constant, accessors, prototypes, options and defaults.
- [Lazy values](./lazy.md): compute a value on first read.
- [TypeScript](./typescript.md): typing the properties you define.
- [API reference](./api.md): every export.
