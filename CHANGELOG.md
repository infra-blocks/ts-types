# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.36.1] - 2026-12-06

### Changed

- Changed the `unreachable` such that it doesn't depend on node's `assert::fail` function
but rather just throws an error instead. This is more portable.

## [0.36.0] - 2026-03-25

### Changed

- Reviewed the `Factory` and `AsyncFactory` utility types. Their arguments have been
reversed so that the first type parameter corresponds to the *return* type, which is
typically the most important when constraining generic factories, and the parameters
type now default to `any[]`. This allows any factory function that returns a `string`,
for example to extend `Factory<string>`.

## [0.35.0] - 2026-03-23

### Removed

- Type guards that only leveraged the `typeof` operator to test value type. Those were
moved to [@infra-blocks/toolkit](https://github.com/infra-blocks/ts-toolkit). Those are:
  - `isBigint`
  - `isBoolean`
  - `isFunction`
  - `isNumber`
  - `isObject`
  - `isString`
  - `isSymbol`
  - `isUndefined`
- Predicates that can be found in [es-toolkit](https://github.com/toss/es-toolkit).
We'll defer to external lib for now. Those are:
  - `isNonNullable`
  - `isNull`
  - `isPlainObject`
  - `isPrimitive`

## [0.34.0] - 2026-03-17

### Added

- The `EmptyObject` utility type aimed at replacing the `{}` type in conditional typings
and intersections.

## [0.33.0] - 2026-03-11

### Added

- The `Defined` type, which aliases the `NotUndefined` type. This is because double
negation breaks people's brain. Easier to read this way. Use whichever mfk.
- The `Nil` type, a union of `null | undefined`.
- The `NotNil` type, which strips out `null` and `undefined` from any type `T`.
This is an alias for `NonNullable`. It's shorter, plays well with `es-toolkit`'s
terminology, and follows `@infra-blocks` naming conventions.
- The `NotNull` type, which strips out `null` from any type `T`.
- The `NoUndefined` type which strips out `undefined` from any type `T`.

### Removed

- The `Nullable` type. It conflicts with the new `nil` terminology and can easily
be replaced by `T | Nil`.

## [0.32.0] - 2026-03-07

### Added

- `AnyRecord` for utilities that want to constrain generics on types that can be
used with `Object` methods, such as `Object.entries`. It allows client code to not directly
use the `any` type in their code, which typically requires a linting exception.

## [0.31.0] - 2026-03-02

### Added

- `RequiredKeys`, the complement to `OptionalKeys`.

## [0.30.0] - 2026-03-02

### Added

- `OptionalKeys` to extract optional keys from a type.

## [0.29.0] - 2026-03-02

### Added

- `ExtendingKeys`, which is basically a working replacement of `KeyOfType`. The latter
had a bug described below, and the former conforms better to the current naming convention
surrounding key types.

### Removed

- Removed `KeyOfType` as it had a nasty bug in it with optional properties. The test did not
cover an object with optional properties. In the previous implementation, if a type had an
object with an optional property, then `undefined` might have been part of the result. See
https://github.com/microsoft/TypeScript/issues/34992

## [0.28.0] - 2026-03-01

### Added

- `isNonNullable`, which assesses whether a value can be assigned to `NonNullable<T>` or
not.

## [0.27.0] - 2026-02-24

### Added

- The `Phantom` type to help keep track of phantom types.

### Changed

- `unreachable` now throws an `AssertionError` if called.

## [0.26.0] - 2026-01-21

### Added

- The `trusted` function, which type casts a value. Useful when the return type
is already known and a type cast is necessary.

## [0.25.0] - 2026-01-15

### Added

- `WithPartial` and `WithRequired` utility types. Those complement the functionalities
of the built-in `Partial` and `Required` by allowing specific field selections. Where
`Partial<T>` turns every field partial, `WithPartial<T, K extends keyof T>` allows the
user to specify *which* fields should be made partial, leaving the others untouched.
Ditto for `WithRequired`.

## [0.24.0] - 2025-12-29

### Changed

- The error type associated to the `ErrorHandler` now defaults to `unknown`. Although
`Error` was more convenient and is idiomatic JS code, `unknown` is more correct as JS allows
to throw anything, not just error types, and we should default to allow for the behavior
the platform allows.

## [0.23.0] - 2025-12-14

### Added

- The `TemplateExpression` type representing types that can be used as a template expression.
This is useful in client code that only wants to dispatch to a template literal. It should
be noted that template literal don't compile with a symbols, and throw `TypeError` when
one is provided. Therefore, `symbols` are excluded from the union.

## [0.22.0] - 2025-12-14

### Added

- The `Brand` utility type.

## [0.21.0] - 2025-12-14

### Added

- `Parser` and `AsyncParser` to represent parsing functions.
- `Transform` and `AsyncTransform` to represent transformations.

## [0.20.0] - 2025-12-06

### Added

- The `AbstractConstructor` utility. This is useful when constraining type parameters
that don't need to actually invoke the constructor, such as `InstanceType<T>` for example.

## [0.19.0] - 2025-12-06

### Changed

- Bumped a bunch of development related libraries. Moved from `eslint` to `biome`, which
resulted in a lot of code reformatting.

### Removed

- Removed support for Node 18 and Node 20. The minimum supported version is now Node 22.

## [0.18.0] - 2025-12-06

### Added

- The `TypeGuard` utility type to represent functional type guards.

## [0.17.0] - 2025-11-30

### Added

- The `MapKeys` utility type that simply maps all keys of a type to a given value.
- The `SameKeys` utility type that is an alias for `MapKeys<T, unknown>`. This one is meant to be
used as a type constraint that forces a type to have the same keys as another, yet impose nothing
on their values. Example:
`class MyTransform<T extends SameKeys<MyType>` declares a class that is parameterized on any 
type as long as they have the same keys as `MyType`. A method can then be made, with the example
signature: `myTransform<K extends keyof MyType>(key: K): T[K]` that takes a key of `MyType` and
transforms it to a value with a type specified by `T`.

## [0.16.0] - 2025-11-29

### Added

- The `Factory` and `AsyncFactory` callable type aliases. Those are similar to `Provider` homologous, the main
difference being that they expect parameters.

## [0.15.0] - 2025-11-08

### Removed

- `Events`, `EmitterLike` and `EmitterLikeBase`: moved those utilities to the [@infra-blocks/emitter](https://www.npmjs.com/package/@infra-blocks/emitter)
package.

## [0.14.0] - 2025-08-21

### Added

- `AsyncProvider`: the async version of the `Provider` that returns a promise.

## [0.13.1] - 2025-07-31

### Fixed

- Fixed legacy import of the module by adding a "main" field to the `package.json`.

## [0.13.0] - 2025-07-24

### Added

- The `Primitive` utility type that regroups all 7 TS/JS primitives:
  - bigint
  - boolean
  - null
  - number
  - string
  - symbol
  - undefined
- The matching `isPrimitive` type guard that checks if a value is a primitive.

## [0.12.0] - 2025-07-24

### Added

- A type predicate (as opposed to a type guard) that tests whether a value is a plain JS
object. It's only true in 2 cases:
  - If the object was created with a literal.
  - If the object was created with the `Object` constructor (`new Object()`).

### Fixed

- The return signature of `isObject`. Previously, the type guard stated `value is object`
as its return type, but this is incorrect. `typeof null` returns `"object"`, but the
typescript `object` type [does not include null values](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-2.html#object-type).
Therefore, the real type that the type guard is checking against is `object | null`, and
not strictly `object`.

## [0.11.0] - 2025-07-23

### Added

- Additional primitive type guards:
  - `isBigint`
  - `isNull` (same as `=== null`)
  - `isObject` (same as `typeof value === "object"`)
  - `isObjectNotNull`
  - `isUndefined`

## [0.10.0] - 2025-07-02

### Added

- `Optional` utility type that allows selectively picking the fields that should be optional.

## [0.9.0] - 2025-07-02

### Removed

- Deprecated `UnpackedPromise` that has been superceded by standard type utility `Awaited`.

## [0.8.0] - 2025-06-28

### Added

- `unreachable` utility function that allows enforcing a switch case statement is
exhaustive.

## [0.7.0] - 2025-06-27

### Added

- `EnvironmentVariables` and `EnvVars` alias. This is one of the most commonly represented types
in our code, so we are alasing it for convenience. It maps to `Record<string, string | undefined>`.

## [0.6.0] - 2024-12-11

### Added

- Events utilities.
  - `Events` base type to describe what valid events are: a listing of field names with their corresponding handler types.
  - `EmitterLike` interface for classes and objects that offer event subscription through the `on` method.
  - `EmitterLikeBase` base class for convenient reusable implementation of emitters that make use of NodeJs emitters internally.

## [0.5.6] - 2024-12-11

### Deprecated

- Marked `UnpackedPromise` as deprecated, since Typescript now comes with the built-in type `Awaited`
that does the same, but probably better.

## [0.5.5] - 2024-05-19

### Changed

- Migrated to the [infra-blocks](https://github.com/infra-blocks) organization.

## [0.5.4] - 2024-04-21

### Added

- This changelog!

## [0.5.3] - 2024-04-13

### Added

- `package.json` search keywords.

## [0.5.2] - 2024-04-08

### Added

- `package.json` repository URL.

## [0.5.1] - 2024-04-07

### Changed

- Split the `README.md` file into `README.md` and `CONTIBUTING.md`.

## [0.5.0] - 2024-03-08

### Added

- `Constructor`

## [0.4.0] - 2024-03-06

### Added

- `Callable`

## [0.3.0] - 2024-02-24

### Added

- CJS compatible build output with package exports.

## [0.2.0] - 2024-01-04

### Added

- `Provider`

## [0.1.1] - 2023-06-28

### Changed

- Code coverage reported with C8 instead of Istanbul.

### Fixed

- `npm run clean` script and `.gitignore` to use the correct artifacts pattern.

## [0.1.0] - 2023-06-27

### Added

- First package version. It includes the following utility functions/types:
  - `Nullable`
  - `Predicate`
  - `ErrorHandler`
  - `UnpackedArray`
  - `UnpackedPromise`
  - `TransitivePartial`
  - `KeyOfType`
  - `isString`
  - `isSymbol`
  - `isNumber`
  - `isFunction`

[0.36.0]: https://github.com/infra-blocks/ts-types/compare/v0.35.0...v0.36.0
[0.35.0]: https://github.com/infra-blocks/ts-types/compare/v0.34.0...v0.35.0
[0.34.0]: https://github.com/infra-blocks/ts-types/compare/v0.33.0...v0.34.0
[0.33.0]: https://github.com/infra-blocks/ts-types/compare/v0.32.0...v0.33.0
[0.32.0]: https://github.com/infra-blocks/ts-types/compare/v0.31.0...v0.32.0
[0.31.0]: https://github.com/infra-blocks/ts-types/compare/v0.30.0...v0.31.0
[0.30.0]: https://github.com/infra-blocks/ts-types/compare/v0.29.0...v0.30.0
[0.29.0]: https://github.com/infra-blocks/ts-types/compare/v0.28.0...v0.29.0
[0.28.0]: https://github.com/infra-blocks/ts-types/compare/v0.27.0...v0.28.0
[0.27.0]: https://github.com/infra-blocks/ts-types/compare/v0.26.0...v0.27.0
[0.26.0]: https://github.com/infra-blocks/ts-types/compare/v0.25.0...v0.26.0
[0.25.0]: https://github.com/infra-blocks/ts-types/compare/v0.24.0...v0.25.0
[0.24.0]: https://github.com/infra-blocks/ts-types/compare/v0.23.0...v0.24.0
[0.23.0]: https://github.com/infra-blocks/ts-types/compare/v0.22.0...v0.23.0
[0.22.0]: https://github.com/infra-blocks/ts-types/compare/v0.21.0...v0.22.0
[0.21.0]: https://github.com/infra-blocks/ts-types/compare/v0.20.0...v0.21.0
[0.20.0]: https://github.com/infra-blocks/ts-types/compare/v0.19.0...v0.20.0
[0.19.0]: https://github.com/infra-blocks/ts-types/compare/v0.18.0...v0.19.0
[0.18.0]: https://github.com/infra-blocks/ts-types/compare/v0.17.0...v0.18.0
[0.17.0]: https://github.com/infra-blocks/ts-types/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/infra-blocks/ts-types/compare/v0.15.0...v0.16.0
[0.15.0]: https://github.com/infra-blocks/ts-types/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/infra-blocks/ts-types/compare/v0.13.1...v0.14.0
[0.13.1]: https://github.com/infra-blocks/ts-types/compare/v0.13.0...v0.13.1
[0.13.0]: https://github.com/infra-blocks/ts-types/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/infra-blocks/ts-types/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/infra-blocks/ts-types/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/infra-blocks/ts-types/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/infra-blocks/ts-types/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/infra-blocks/ts-types/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/infra-blocks/ts-types/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/infra-blocks/ts-types/compare/v0.5.5...v0.6.0
[0.5.5]: https://github.com/infra-blocks/ts-types/compare/v0.5.4...v0.5.5
[0.5.4]: https://github.com/infra-blocks/ts-types/compare/v0.5.3...v0.5.4
[0.5.3]: https://github.com/infra-blocks/ts-types/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/infra-blocks/ts-types/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/infra-blocks/ts-types/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/infra-blocks/ts-types/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/infra-blocks/ts-types/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/infra-blocks/ts-types/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/infra-blocks/ts-types/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/infra-blocks/ts-types/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/infra-blocks/ts-types/releases/tag/v0.1.0
