# Coding Standards

Language-agnostic hard rules for production code. Stack-specific rules live in `backend.md` and `frontend.md`. When repo style conflicts with this file, follow the **existing repository convention** and note the conflict in the PR.

---

## Size Limits

| Unit | Soft limit | Hard limit | Action when exceeded |
|------|------------|------------|----------------------|
| Function / method | 40 lines | 80 lines | Extract helpers or split responsibilities |
| File | 400 lines | 800 lines | Split by concern (not by arbitrary line count alone) |
| Function parameters | 4 | 6 | Introduce a parameter object / options type |
| Nesting depth | 3 | 4 | Early return, extract function, or polymorphism |
| Cognitive branches in one function | — | Prefer ≤5 significant branches | Split |

Empty lines, comments, and closing braces count toward line limits.

**Why:** Oversized units hide bugs and block review. Reviewers cannot hold 200-line functions in working memory.

---

## Control Flow

- Prefer early returns over deep `if/else` nesting.
- Avoid `else` after `return`/`throw`.
- Boolean parameters that flip behavior (`createUser(data, true)`) are forbidden; use named options or separate methods (`createUser` / `createUserAndNotify`).
- Magic numbers must be named constants except `0`, `1`, and obvious indices in tight loops.
- No fall-through `switch` cases unless explicitly commented and tested.

```text
// BAD
function pay(order, flag) {
  if (flag) { ... } else { ... }
}

// GOOD
function payImmediately(order) { ... }
function schedulePayment(order) { ... }
```

---

## Naming

- Names reveal intent: `isEligibleForRefund`, not `check` or `flag`.
- Functions are verbs/verb phrases: `calculateTotal`, `fetchOrders`.
- Booleans start with `is`, `has`, `can`, `should`.
- Avoid abbreviations except universal ones (`id`, `url`, `http`, `db`).
- Do not encode types in names (`strName`, `arrUsers`) unless the language requires Hungarian notation (it does not here).
- See `conventions/naming.md` for full conventions.

---

## Error Handling

- Never swallow exceptions/errors with empty `catch` / ignored promises.
- Catch only when you can recover, enrich context, translate to a domain error, or log-and-rethrow at a boundary.
- Wrap low-level errors with typed application errors that preserve `cause`.
- Fail fast on violated invariants.
- User-facing errors must not leak stack traces, SQL, or internal paths.
- Async code: always `await` or explicitly void-with-logging; never leave floating promises.

```text
// BAD
try { await save(order); } catch (e) {}

// GOOD
try {
  await save(order);
} catch (e) {
  logger.error("order.save_failed", { orderId: order.id, err: e });
  throw new OrderPersistenceError("Failed to save order", { cause: e });
}
```

**Why:** Swallowed errors become production incidents with no signal.

---

## Null / Optional Handling

- Prefer explicit `Optional` / nullable types over sentinel values (`-1`, `""`).
- Do not return `null` from collections APIs — return empty lists.
- Validate nullability at system boundaries; keep inner domain free of defensive null checks for impossible states.
- Avoid deep optional chaining that hides missing data (`a?.b?.c?.d`) without logging or handling the miss.

---

## Immutability & Side Effects

- Prefer immutable data for values passed across layers.
- Pure functions for calculations (pricing, eligibility); side effects at the edges.
- Do not mutate function arguments unless the API is explicitly in-place and documented.
- Shared mutable state requires synchronization or confinement to a single owner.

---

## Comments

- Comments explain **why**, not what the next line does.
- Delete comments that restate code.
- `TODO` / `FIXME` must include owner or ticket ID and are not allowed to ship on critical paths without tracking.
- Do not comment out dead code — delete it; git retains history.
- Public APIs of libraries/modules get doc comments with parameters, returns, and errors.

---

## Duplication

- Search the codebase before creating a helper, constant, type, or component.
- Never create duplicate utilities with slightly different names (`formatDate` / `dateFormat` / `fmtDate`).
- Three-strike rule: extract shared logic on the third real duplicate, not the first speculative one.
- Copy-paste across feature modules is acceptable temporarily if extraction would create a wrong abstraction; add a comment with ticket to consolidate.

---

## Types & Contracts

- Prefer static types / schemas at boundaries (TypeScript types, Pydantic, JSON Schema, OpenAPI).
- Do not use `any` / untyped maps for domain objects without justification and a tracking comment.
- Validate untrusted input with a schema library; do not trust client types.
- Keep DTOs and domain models separate when fields or validation differ.

---

## Concurrency

- Document thread-safety assumptions on shared services.
- Avoid locking in request handlers for long I/O; use DB transactions or queues.
- For async workers: make handlers idempotent.
- Never assume request-local data is safe on a singleton without clearing per request.

---

## I/O & Timeouts

- Every external request (HTTP, DB, Redis, gRPC, SMTP) requires an explicit timeout.
- Default “infinite” timeouts are forbidden in production config.
- Retry only idempotent operations, with exponential backoff and jitter, and a max attempt count.
- Cancel work when the caller cancels (propagate abort signals / context).

**Why:** Hung sockets exhaust thread/connection pools and take down the service.

---

## Logging in Code

- Use structured logging APIs, not string-concatenated ad-hoc prints in production paths.
- Log at boundaries and on failures; do not log every line of happy-path business logic at `info`.
- Never log secrets, tokens, passwords, full card numbers, or raw PII beyond policy — see `logging.md` and `security.md`.

---

## Dependencies in Code

- Do not add a new third-party library for a one-liner solvable with stdlib or existing deps.
- Pin versions per `dependencies.md`.
- Import only what you use; remove unused imports in the same PR.

---

## Formatting & Style

- Use the project formatter (Prettier, Black, gofmt, rustfmt, etc.) — do not hand-format against the tool.
- Match existing import order, quote style, and naming in the file you edit.
- Minimal diffs: do not reformat unrelated regions.
- Do not mix drive-by refactors with feature work unless required for the change.

---

## Dead Code

- Remove unreachable code, unused exports, and feature flags that are permanently on/off after cleanup window.
- Do not leave `if (false)` blocks.
- Agents must not delete code they do not understand — investigate first, then remove with explanation.

---

## Testing Expectation (Code Side)

- New business logic ships with tests at the appropriate level (see `testing.md`).
- Bug fixes include a regression test that fails before the fix.
- Do not commit `only` / `skip` / `focus` tests.

---

## Self-Review Checklist (Author)

- [ ] Functions stay within size limits or are intentionally documented exceptions
- [ ] No swallowed errors; no floating promises
- [ ] No secrets in code or logs
- [ ] External I/O has timeouts
- [ ] No duplicate utilities introduced
- [ ] Diff is minimal and on-style
- [ ] Tests updated
- [ ] No commented-out code blocks
