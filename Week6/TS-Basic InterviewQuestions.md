# TypeScript Interview Questions

## Beginner

### 1. What is TypeScript, and why use it over JavaScript?
TypeScript is a superset of JavaScript that adds static types. It compiles down to plain JavaScript. The main benefits are catching errors at compile time, better editor support (autocomplete, refactoring) and code that documents itself.

### 2. What are the basic types in TypeScript?
`string`, `number`, `boolean`, `null`, `undefined`, `bigint`, `symbol`, `object`, arrays (`number[]` or `Array<number>`), tuples, enums, `any`, `unknown`, `never` and `void`.

### 3. What's the difference between `any` and `unknown`?
Both accept any value. `any` turns off type checking completely. `unknown` makes you narrow the type (with `typeof`, `instanceof` and so on) before you can use the value, so it's the safer choice.

### 4. What is `never`?
`never` is the type of values that can never occur. Examples are a function that always throws or loops forever, or the leftover type in an exhaustive `switch`.

### 5. What's the difference between `interface` and `type`?
Both can describe object shapes. Only interfaces support declaration merging (declaring the same interface twice combines the two), and they extend with `extends`. Only type aliases can describe unions, tuples, primitives, and mapped or conditional types. A common rule of thumb is interfaces for public object contracts and `type` for everything else.

### 6. What are optional and readonly properties?
`name?: string` means the property may be missing. `readonly id: number` means it can't be reassigned after the object is created.

### 7. What is type inference?
TypeScript works out a type when you don't write one. For example, `let x = 5` gives `x` the type `number`.

### 8. What are union and intersection types?
A union (`A | B`) is a value that is either A or B. An intersection (`A & B`) is a value that is both A and B at once.

## Intermediate

### 9. What is type narrowing? Name some ways to do it.
Narrowing refines a broad type to a more specific one inside a block of code. Ways to do it:

- `typeof` checks
- `instanceof`
- the `in` operator
- equality checks
- truthiness checks
- discriminated unions
- custom type guards

### 10. What is a discriminated union?
It's a union whose members share a literal "tag" property, which lets TypeScript narrow safely:

```ts
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; side: number };

function area(s: Shape) {
  switch (s.kind) {
    case "circle": return Math.PI * s.radius ** 2;
    case "square": return s.side ** 2;
  }
}
```

### 11. What is a user-defined type guard?
It's a function whose return type is a type predicate:

```ts
function isString(x: unknown): x is string {
  return typeof x === "string";
}
```

### 12. What are generics, and why use them?
Generics let you write reusable code that keeps type information:

```ts
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}
```

### 13. What are generic constraints?
A constraint limits which types a generic accepts, for example `<T extends { length: number }>`.

### 14. Explain `keyof` and `typeof` in type positions.
`keyof T` gives a union of `T`'s keys. `typeof value` gets the type of a variable. They're often combined, as in `keyof typeof config`.

### 15. Name some built-in utility types.

- `Partial<T>`, `Required<T>`, `Readonly<T>`
- `Pick<T, K>`, `Omit<T, K>`, `Record<K, V>`
- `Exclude<T, U>`, `Extract<T, U>`, `NonNullable<T>`
- `ReturnType<F>`, `Parameters<F>`, `Awaited<T>`

### 16. What's the difference between `enum` and a union of string literals?
Enums generate JavaScript at runtime, except `const enum`, which is inlined. Literal unions (`"a" | "b"`) exist only at the type level and are lighter, so many teams prefer them. An alternative is an `as const` object combined with `keyof typeof`.

### 17. What does `as const` do?
It infers the narrowest literal types and makes everything `readonly`. For example, `["a", "b"] as const` becomes `readonly ["a", "b"]`.

### 18. What is type assertion, and how does it differ from casting?
`value as Type` tells the compiler to trust you. Unlike a cast, it does no runtime conversion or checking. Overusing it hides bugs.

### 19. What does the non-null assertion operator `!` do?
`obj!.prop` tells TypeScript the value isn't `null` or `undefined`. It's unsafe if you're wrong.

### 20. What is structural typing?
TypeScript compares types by their shape, not by their name. Any object with the required properties is compatible, even if it was never declared as that type. This is also called "duck typing".

## Advanced

### 21. What are mapped types?
A mapped type builds a new type by transforming each property of an existing one:

```ts
type Optional<T> = { [K in keyof T]?: T[K] };
```

### 22. What are conditional types?
A conditional type picks a type based on a condition, written `T extends U ? X : Y`. It distributes over unions when `T` is a bare type parameter.

### 23. What does `infer` do?
It extracts a type inside a conditional type:

```ts
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;
```

### 24. What are template literal types?
They're string types built from other types:

```ts
type EventName = `on${Capitalize<"click" | "hover">}`; // "onClick" | "onHover"
```

### 25. How do you implement exhaustiveness checking?
Assign the leftover value to `never` in the `default` branch:

```ts
default: {
  const _exhaustive: never = s;
  return _exhaustive;
}
```

If someone adds a new member to the union and forgets to handle it, compilation fails.

### 26. What is the `satisfies` operator?
It checks that a value matches a type without widening the value's inferred type:

```ts
const config = { port: 3000 } satisfies Record<string, number>;
```

### 27. Explain covariance and contravariance in TypeScript.
Return types are covariant: a function returning a subtype can stand in for one returning the supertype. Parameter types are contravariant under `strictFunctionTypes`, which applies to function-type syntax but not to method syntax. TS 4.7 added the `in` and `out` variance annotations for generics.

### 28. What are declaration files (`.d.ts`)?
They hold type information only, with no implementation. They describe JavaScript libraries, and many come from DefinitelyTyped as `@types/*` packages.

### 29. What is declaration merging and module augmentation?
TypeScript combines declarations that share a name, such as two interfaces or a namespace and a function. Module augmentation uses this to extend a third-party library's types:

```ts
declare module "express" {
  interface Request { user?: User }
}
```

### 30. What are important `tsconfig` options?

- `strict` and its sub-flags: `strictNullChecks`, `noImplicitAny`
- `target`, `module`, `moduleResolution`
- `noUncheckedIndexedAccess`
- `esModuleInterop`
- `paths`, `baseUrl`
- `declaration`
