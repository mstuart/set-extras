<div align="center">
  <img
    src="docs/assets/logo.svg"
    alt="set-extras — Set algebra operations — union, intersection, difference, symmetric difference, subset, superset"
    width="720"
  >
</div>

<p align="center">
  <strong
    >Set algebra operations — union, intersection, difference, symmetric
    difference, subset, superset</strong
  >
</p>

<p align="center">
  <a href="https://github.com/mstuart/set-extras/actions/workflows/main.yml"
    ><img
      src="https://github.com/mstuart/set-extras/actions/workflows/main.yml/badge.svg"
      alt="CI"
    ></a
  >
  <a href="LICENSE"
    ><img
      src="https://img.shields.io/badge/license-MIT-blue.svg"
      alt="License: MIT"
    ></a
  >
  <a href="https://www.npmjs.com/package/set-extras"
    ><img src="https://img.shields.io/npm/v/set-extras?label=npm" alt="npm"></a
  >
  <img
    src="https://img.shields.io/badge/node-%E2%89%A520-339933.svg"
    alt="Node 20+"
  >
  <a href="https://deepwiki.com/mstuart/set-extras"
    ><img src="https://deepwiki.com/badge.svg" alt="Ask DeepWiki"></a
  >
  <a href="https://socket.dev/npm/package/set-extras"
    ><img
      src="https://socket.dev/api/badge/npm/package/set-extras"
      alt="Socket"
    ></a
  >
</p>

---

## Install

```sh
npm install set-extras
```

## Usage

```js
import {
  union,
  intersection,
  difference,
  symmetricDifference,
  isSubset,
  isSuperset,
} from "set-extras";

union(new Set([1, 2]), new Set([2, 3]));
//=> Set {1, 2, 3}

intersection(new Set([1, 2, 3]), new Set([2, 3, 4]));
//=> Set {2, 3}

difference(new Set([1, 2, 3]), new Set([2, 3, 4]));
//=> Set {1}

symmetricDifference(new Set([1, 2, 3]), new Set([2, 3, 4]));
//=> Set {1, 4}

isSubset(new Set([1, 2]), new Set([1, 2, 3]));
//=> true

isSuperset(new Set([1, 2, 3]), new Set([1, 2]));
//=> true
```

## API

All operations use native Set equality: `NaN` equals `NaN`, signed zeros are equivalent, and objects are compared by identity. Neither input set is modified.

### union(setA, setB)

Returns a new Set with all elements from both sets.
Elements from `setA` appear first in insertion order, followed by elements unique to `setB` in its insertion order.

### intersection(setA, setB)

Returns a new Set with elements present in both sets.
The result follows `setA`'s insertion order.

### difference(setA, setB)

Returns a new Set with elements in `setA` but not in `setB`.
The result follows `setA`'s insertion order.

### symmetricDifference(setA, setB)

Returns a new Set with elements in either set but not both.
Elements unique to `setA` appear first, followed by elements unique to `setB`, preserving insertion order within each group.

### isSubset(setA, setB)

Returns `true` if all elements of `setA` are in `setB`.

### isSuperset(setA, setB)

Returns `true` if all elements of `setB` are in `setA`.

## Related

- [map-extras](https://github.com/mstuart/map-extras) - Utility functions for JavaScript Map

## License

MIT
