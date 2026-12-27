> For AI agents: the complete documentation index is available at https://christophehurpeau.github.io/object-properties/llms.txt, the full documentation bundle is available at https://christophehurpeau.github.io/object-properties/llms-full.txt.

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

- [Choosing a function](https://christophehurpeau.github.io/object-properties/choosing.md): property or constant, accessors, prototypes, options and defaults.
- [Lazy values](https://christophehurpeau.github.io/object-properties/lazy.md): compute a value on first read.
- [TypeScript](https://christophehurpeau.github.io/object-properties/typescript.md): typing the properties you define.
- [API reference](https://christophehurpeau.github.io/object-properties/api.md): every export.
