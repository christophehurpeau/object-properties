> For AI agents: the complete documentation index is available at https://christophehurpeau.github.io/object-properties/llms.txt, the full documentation bundle is available at https://christophehurpeau.github.io/object-properties/llms-full.txt.

# Lazy values

`defineLazyProperty` and `defineLazyConstant` call the callback on the first read, then replace the getter with the returned value. The callback does not run again.

```ts
import { defineLazyConstant } from "object-properties";

const report = { lines: [3, 4] } as { lines: number[]; readonly total: number };

defineLazyConstant(report, "total", function (this: typeof report) {
  console.log("computing");
  return this.lines.reduce((sum, line) => sum + line, 0);
});

console.log(report.total); // "computing", then 7
console.log(report.total); // 7
```

After the first read, `defineLazyProperty` leaves a property that can be assigned, and `defineLazyConstant` a constant.

## On a prototype

`definePrototypeLazyProperty` and `definePrototypeLazyConstant` run the callback once for each instance, with the instance as `this`, and store the value on the instance.

```ts
import { definePrototypeLazyProperty } from "object-properties";

class Post {
  declare tags: string[];
}
definePrototypeLazyProperty(Post, "tags", (): string[] => []);

const first = new Post();
first.tags.push("news");

console.log(first.tags); // ["news"]
console.log(new Post().tags); // []
```

Do not read the property on the prototype itself (`Post.prototype.tags`): the value would be stored there and shared by every instance that has not read it yet.

## Before the first read

- The property only has a getter. **Assigning to it throws** a `TypeError` in strict mode, with `defineLazyProperty` too. Read it once first, or define it again with `defineProperty`.
- `enumerable` already applies. `writable` and `configurable` apply from the first read: until then even a lazy constant can be deleted or defined again.
- Listing an enumerable lazy property with object spread or `JSON.stringify` reads it, so it runs the callback.

## When the callback fails or is async

- If the callback throws, nothing is stored and the next read calls it again.
- An `async` callback stores its promise. Every read gives the same promise, also when it is rejected.
- If the object was frozen or sealed before the first read, that read throws because the value cannot be stored. Read the property before freezing the object.

## Computing again

Deleting the stored value of a `definePrototypeLazyProperty` on an instance makes the next read run the callback again. On an object, `delete` removes a `defineLazyProperty` property altogether: define it again.

```ts
import { definePrototypeLazyProperty } from "object-properties";

class Cart {
  prices: number[] = [];
  declare total?: number;
}
definePrototypeLazyProperty(Cart, "total", function (this: Cart) {
  return this.prices.reduce((sum, price) => sum + price, 0);
});

const cart = new Cart();
console.log(cart.total); // 0

cart.prices.push(5);
console.log(cart.total); // 0

delete cart.total;
console.log(cart.total); // 5
```
