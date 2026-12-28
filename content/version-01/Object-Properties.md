---
date: 2026-12-24 09:00:00 +0700
title: Object Properties
group: JS TUTORIAL
sorts: 117
terms: programming
owner: Intania Arzaqina
description: Accessing, adding, updating, and managing key-value properties on JavaScript objects.
---

## General
Objects store data as key-value pairs called properties, which can be read, added, updated, or deleted.

## Attribute
- Dot notation (`obj.key`), bracket notation (`obj["key"]`), computed keys

## Example
```javascript
const user = { name: "Intania", role: "Developer" };
user["track"] = "Docs";
console.log(user.name, user.track);
