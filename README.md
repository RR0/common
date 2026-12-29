# @rr0/common

[![npm](https://img.shields.io/npm/v/@rr0/common)](https://www.npmjs.com/package/@rr0/common)

Small, typed, dependency-free utilities shared by the [`@rr0` packages](#related-packages): null checks, assertions
that work both in Node and in browsers, errors with a cause, and a few common types.

## Installation

```shell
npm install @rr0/common
```

This is an ES module (`import`, not `require`), with its TypeScript declarations included.

## Usage

```js
import { Assert, Gender, ObjectUtils, RR0Error, StringUtils } from "@rr0/common"

ObjectUtils.isSet(0)      // true: 0, "" and false are values
ObjectUtils.isSet(null)   // false

const name = ObjectUtils.asSet(user.name, "name is required")  // throws an AssertionError if undefined or null

StringUtils.toString("a") // "\"a\"": strings are quoted, other values use their own toString()

const assert = await Assert.getInstance()
assert.ok(name.length > 0, "name is empty")
```

## API

### `ObjectUtils`

| Method                  | Result                                                                                              |
|-------------------------|-----------------------------------------------------------------------------------------------------|
| `isUndefined(val)`      | `true` if `val` is strictly `undefined`                                                             |
| `isDefined(val)`        | `true` if `val` is anything but `undefined` (so `null` is defined)                                  |
| `isNotSet(val)`         | `true` if `val` is `undefined` or `null`                                                            |
| `isSet(val)`            | `true` if `val` is neither `undefined` nor `null`                                                   |
| `asSet(val, message?)`  | `val`, typed as neither `undefined` nor `null`. Throws an `AssertionError` with `message` otherwise |

### `StringUtils`

`StringUtils.toString(val)` returns a printable representation of `val`: quoted if it is a string, `undefined` if it is
`undefined`, and `val.toString()` otherwise.

### `Assert`

`await Assert.getInstance()` returns the assertions suited to the environment, whose `ok(value, message?)` method:

- throws an `RR0AssertionError` in Node (relying on `node:assert`);
- only logs the failure in a browser (relying on `console.assert`), **without throwing**.

### Errors

- `RR0Error(message, cause?)` is an `Error` that keeps the error it was caused by, as `cause`.
- `RR0AssertionError(message?, cause?)` is the `RR0Error` thrown by `Assert`.

### Types

- `KeyValue<V>` is an object whose values are all of type `V` (`any` by default).
- `UserPreferences` is an object with a `locale`.
- `Gender` is an enumeration: `neutral`, `male` or `female`.

## Related packages

- [`@rr0/lang`](https://www.npmjs.com/package/@rr0/lang): typed messages and translation
- [`@rr0/time`](https://www.npmjs.com/package/@rr0/time): fuzzy dates, intervals and durations (EDTF)
- [`@rr0/place`](https://www.npmjs.com/package/@rr0/place): places and coordinates
- [`@rr0/data`](https://www.npmjs.com/package/@rr0/data): people, organizations, events and sources

## Development

```shell
npm install
npm test
npm run build
```

See the [change log](https://github.com/RR0/common/blob/master/CHANGELOG.md).

## License

[MIT](LICENSE)
