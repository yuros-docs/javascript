---
date: 2026-12-24 09:00:00 +0700
title: Function Callbacks
group: JS ADVANCED
sorts: 249
terms: programming
owner: Intania Arzaqina
description: Passing and executing callback functions in synchronous and asynchronous JavaScript flows.
---

## General
A callback is a function passed as an argument to another function to be executed synchronously or after an operation completes.

## Attribute
- Higher-order functions, error-first callbacks, async event/timer hooks

## Example
```javascript
function formatValue(input, callback) {
    callback(input.trim().toUpperCase());
}
formatValue("  hello  ", (out) => console.log(out));
