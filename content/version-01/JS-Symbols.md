---
date: 2026-12-24 09:00:00 +0700
title: JS Symbols
group: JS TUTORIAL
sorts: 16
terms: programming
owner: Intania Arzaqina
description: Unique primitive Symbol identifiers and their use as non-colliding object keys.
---

## General
`Symbol` is a primitive type that creates unique identifiers, commonly used as non-colliding property keys.

## Attribute
- `Symbol("desc")`, `Symbol.for()`, `Object.getOwnPropertySymbols()`

## Example
```javascript
const id = Symbol("id");
const record = { [id]: 42 };
console.log(record[id]);
