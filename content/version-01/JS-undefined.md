---
date: 2026-12-24 09:00:00 +0700
title: JS undefined
group: JS TUTORIAL
sorts: 22
terms: programming
owner: Intania Arzaqina
description: Understanding undefined values, uninitialized variables, and typeof checks in JavaScript.
---

## General
`undefined` indicates a declared variable with no assigned value, a missing property, or a function without an explicit return value.

## Attribute
- `typeof x === "undefined"`, strict equality `x === undefined`

## Example
```javascript
let value;
console.log(value, typeof value);
