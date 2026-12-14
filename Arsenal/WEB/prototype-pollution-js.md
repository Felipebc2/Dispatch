---
id: prototype-pollution-js
category: WEB
tags: [prototype-pollution, javascript, nodejs, __proto__, constructor-prototype, object-merge, lodash, deep-merge, query-parser, gadget, rce-gadget, client-side-pollution, xss-gadget, json-body]
tools: []
manuals: []
title: "Prototype pollution (JS/Node): poison Object.prototype to reach a gadget"
difficulty: hard
created: 2026-12-14
updated: 2026-12-14
related: [nosql-injection, command-injection, ssti-template-injection, stored-xss-admin-bot-cookie-exfil]
---

## How to recognize this pattern

- A Node/JS app does a **recursive merge / deep clone / `Object.assign`-style copy** of
  attacker-controlled JSON into an existing object: config loaders, `lodash.merge`/`defaultsDeep`,
  `req.query` parsers (`qs`), settings/profile update endpoints.
- You can supply the keys `__proto__`, `constructor`, or `prototype` inside a JSON body or a bracketed
  query string (`?a[__proto__][x]=y`).
- The win is never the pollution itself — it's a **gadget**: some later code reads an attribute it
  expects to be absent and now finds your polluted value. The challenge source usually hands you the
  gadget; find it.

## The core idea

In JS every object inherits from `Object.prototype`. If a merge writes to `obj.__proto__.x = v`, then
**every** object in the process now has `.x === v` by default. Downstream code that does
`if (user.isAdmin)` or `options.shell || "..."` suddenly sees your injected value.

## Method

### 1. Confirm pollution

Send the poison, then probe a fresh empty object for the property:
```bash
# JSON body
curl -s "$B/update" -H 'Content-Type: application/json' \
  -d '{"__proto__":{"polluted":"yes"}}'
# query-string form (qs parser)
curl -s "$B/update?__proto__[polluted]=yes"
```
If a later response reflects `polluted` on an object that never set it (or a debug route shows it),
pollution works. Client-side: in the browser console, `({}).polluted` returns `"yes"`.

### 2. Find the gadget (this is the real work)

Read the source for a property read that your pollution can satisfy, e.g.:
- **Auth gadget:** `if (user.isAdmin)` where `isAdmin` is never set for normal users →
  pollute `{"__proto__":{"isAdmin":true}}`.
- **RCE gadget (child_process):** `child_process.spawn(cmd, args, options)` where `options.shell`,
  `options.env`, or `options.NODE_OPTIONS` is unset → pollute it to inject a command / preload file.
  Classic: `{"__proto__":{"argv0":"node","shell":"/proc/self/exe","NODE_OPTIONS":"--require /proc/self/environ"}}`.
- **Template/SSTI gadget:** pollute a template engine's internal option to inject into the compiled
  template (bridges to `ssti-template-injection`).
- **Client-side XSS gadget:** pollute a sanitizer/config option read by the DOM, turning pollution
  into stored/DOM XSS.

### 3. Fire it

Trigger the code path that reads the gadget (re-login for `isAdmin`, hit the endpoint that spawns a
process, render the template). Pollution persists for the process lifetime, so order: pollute, then
trigger.

## Gotchas

- The merge must recurse into nested objects **and** not block `__proto__`/`constructor`. Patched
  `lodash` and `Object.create(null)` targets are immune — if the probe in step 1 fails, the vector
  is closed, move on.
- Pollution is process-global and sticky; in a forked/clustered app you may need to hit the same
  worker that will run the gadget.
- `constructor[prototype][x]` is the alternate path when `__proto__` is filtered as a literal key.
- Without a reachable gadget, prototype pollution is a dead end in a CTF — don't report "I polluted
  the prototype" as a solve; find what reads the property.

## Related / Cross-reference

- `nosql-injection`: both abuse structured JSON input the app parses into objects; often the same
  entry points.
- `command-injection` / `ssti-template-injection`: the usual RCE gadgets pollution bridges into.
- `stored-xss-admin-bot-cookie-exfil`: client-side pollution → DOM XSS gadget, stolen via the bot.
