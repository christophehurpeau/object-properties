<h1 align="center">
  object-properties
</h1>

<p align="center">
  Shortcuts to Object.defineProperty and Object.defineProperties
</p>

<p align="center">
  <a href="https://npmjs.org/package/object-properties"><img src="https://img.shields.io/npm/v/object-properties.svg?style=flat-square" alt="npm version"></a>
  <a href="https://npmjs.org/package/object-properties"><img src="https://img.shields.io/npm/dw/object-properties.svg?style=flat-square" alt="npm downloads"></a>
  <a href="https://npmjs.org/package/object-properties"><img src="https://img.shields.io/node/v/object-properties.svg?style=flat-square" alt="node version"></a>
  <a href="https://npmjs.org/package/object-properties"><img src="https://img.shields.io/npm/types/object-properties.svg?style=flat-square" alt="types"></a>
  <a href="https://codecov.io/gh/christophehurpeau/object-properties"><img src="https://img.shields.io/codecov/c/github/christophehurpeau/object-properties/main.svg?style=flat-square"></a>
  <a href="https://github.com/christophehurpeau/object-properties/actions/workflows/reviewtools.yml"><img src="https://reviewtools.chapplications.com/api/badges/github/christophehurpeau/object-properties/coverage.svg?project=object-properties" alt="coverage"></a>
  <a href="https://github.com/christophehurpeau/object-properties/actions/workflows/reviewtools.yml"><img src="https://reviewtools.chapplications.com/api/badges/github/christophehurpeau/object-properties/size.svg?project=object-properties" alt="bundle size"></a>
  <a href="https://christophehurpeau.github.io/object-properties/"><img src="https://img.shields.io/website.svg?down_color=lightgrey&down_message=offline&up_color=blue&up_message=online&url=https%3A%2F%2Fchristophehurpeau.github.io%2Fobject-properties%2F?style=flat-square"></a>
</p>

## Install

```sh
npm install object-properties
```

## Usage

```ts
import { defineConstant, defineLazyProperty } from "object-properties";

const user = { name: "Ada" } as {
  name: string;
  readonly id: number;
  initial: string;
};

defineConstant(user, "id", 1);
defineLazyProperty(user, "initial", () => user.name.charAt(0));

console.log(user.id); // 1
console.log(user.initial); // "A", computed on first read
console.log(Object.keys(user)); // ["name"], not enumerable by default
```

## Documentation

- [Introduction](https://christophehurpeau.github.io/object-properties/)
- [Choosing a function](https://christophehurpeau.github.io/object-properties/choosing.html)
- [Lazy values](https://christophehurpeau.github.io/object-properties/lazy.html)
- [TypeScript](https://christophehurpeau.github.io/object-properties/typescript.html)
- [API reference](https://christophehurpeau.github.io/object-properties/api.html)

## License

[ISC](https://github.com/christophehurpeau/object-properties/blob/master/LICENSE)
