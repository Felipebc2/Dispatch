---
id: graphql-introspection-abuse
category: WEB
tags: [graphql, introspection, schema-dump, hidden-query, hidden-mutation, idor, field-suggestion, batching, alias-batching, graphql-injection, apollo, authz-bypass, overfetch]
tools: []
manuals: []
title: "GraphQL abuse: introspect the schema, then reach hidden queries/fields"
difficulty: medium
created: 2026-12-14
updated: 2026-12-14
related: [sqli-union-authbypass, flask-weak-secret-session-forge, generic-recon-scanner]
---

## How to recognize this pattern

- A single endpoint (`/graphql`, `/api/graphql`, `/query`, `/v1/graphql`) that takes a JSON body with
  a `query` field and answers with `{"data": ...}` / `{"errors": ...}`.
- A JS front-end that POSTs GraphQL; a GraphiQL/Playground UI; or an error like
  `"Must provide query string"` on a GET.
- The flag/secret sits behind a **field, query, or mutation the UI never calls** — GraphQL exposes
  the whole schema to anyone who asks, and authorization is frequently enforced per-UI-flow, not
  per-field.

## Method

### 1. Dump the schema (introspection)

```bash
Q='{"query":"{__schema{types{name fields{name args{name} type{name ofType{name}}}}}}"}'
curl -s "$B/graphql" -H 'Content-Type: application/json' -d "$Q" | jq .
```
A fuller query also lists the root `queryType`/`mutationType` names. Scan the dump for suggestive
fields: `user`, `users`, `flag`, `secret`, `admin`, `internal`, `me`, `allUsers`, any mutation like
`promoteUser`, `resetPassword`.

### 2. Introspection disabled? Recover the schema anyway

- **Field suggestions:** most servers (graphql-js) reply to a wrong field with
  `Did you mean "secretFlag"?` — brute-force field names against that hint.
- **Clairvoyance-style** tooling automates this; or just try the obvious names from step 1.
- Error messages on bad arguments leak expected types.

### 3. Call the hidden query / field

```bash
curl -s "$B/graphql" -H 'Content-Type: application/json' \
  -d '{"query":"{ user(id:2){ id email flag } }"}'
```
Two frequent wins:
- **IDOR / broken object-level authz:** iterate `id` (or a UUID you leaked) to read other users'
  objects the UI would never request. Pair with the auth notes in `flask-weak-secret-session-forge`
  when a field is gated by a weak session.
- **Over-privileged mutation:** call a mutation the UI hides (role change, token issue) directly.

### 4. Alias batching (beat rate limits / brute force in one request)

GraphQL lets you run many aliased calls in a single POST — use it to brute-force an id/OTP or dump a
range without N round-trips:
```bash
curl -s "$B/graphql" -H 'Content-Type: application/json' -d '{"query":"{
  a: user(id:1){email flag}
  b: user(id:2){email flag}
  c: user(id:3){email flag}
}"}'
```

## Gotchas

- Content-Type matters: most servers want `application/json` with a `query` key; some also accept
  `application/graphql` (raw body) or GET `?query=`. Try each if one 400s.
- Introspection off ≠ schema secret: field suggestions usually leak it. Don't give up at the first
  `GraphQL introspection is not allowed`.
- Authorization in GraphQL is per-resolver; a field missing from the UI is often **not** access-
  controlled. Always try the hidden field before assuming it's protected.
- `jq` the response — errors carry the useful hints (`Did you mean`, expected types), not just data.

## Related / Cross-reference

- `sqli-union-authbypass`: a resolver that builds a SQL query from your arg can still be SQL-injectable
  under the GraphQL layer.
- `flask-weak-secret-session-forge`: when a hidden field is gated by a forgeable session/JWT.
- `generic-recon-scanner`: locate the GraphQL endpoint and the Playground UI.
