---
date: 2026-12-24 09:00:00 +0700
title: Function Parameters
group: JS TUTORIAL
sorts: 47
terms: programming
owner: Intania Arzaqina
description: Named parameters, default values, and rest parameters in JavaScript functions.
---

## General
Parameters are named placeholders in a function signature that receive arguments when invoked.

## Attribute
- Default parameters, rest parameters (`...args`), destructuring

## Example
```javascript
function greet(name = "Guest", ...tags) {
    return `${name}: ${tags.join(", ")}`;
}
