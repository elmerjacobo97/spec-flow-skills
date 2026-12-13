# Testing discipline for `/spec-impl`

Consult this reference when implementing steps in a project with a test suite. Keep it simple: verify behavior through public seams, one vertical slice at a time.

## 1. Vertical slices (never horizontal slicing)

Work one step → one failing test (red) → minimal code to make it pass (green) → next step.
Do **not** write all tests for a group upfront before implementing, and do **not** mix structural refactoring into the red-green loop — keep the implementation minimal and leave deeper structural cleanup for the review stage (`/spec-verify`).

## 2. Pre-agreed seams

- Read the spec's **Testing seams** block first and exercise those public interfaces.
- If the spec omits seams (older spec) and the project has a test suite, state the seam(s) you will test before writing the first test — 1 line noting what each seam catches and what it leaves out.
- Prefer an existing, high-level public seam over adding new internal test hooks.

## 3. Verification cadence

- **Per step:** run typecheck (if any) and only the affected test file(s).
- **End of group:** run the full test suite (and build/lint if fast) once before stopping for review.

## 4. Three test anti-patterns to avoid

### Implementation-coupled tests
Test through the public interface, not private helpers or side-channels.

- **Bad:** mocking internal collaborators (`paymentService.charge`) or querying a raw DB table to assert an effect that has a public getter.
- **Good:** calling `checkout.complete(order)` and asserting via `orders.getById(order.id)`.

### Tautological tests
Derive `expected` from the acceptance criterion or a worked example — never by recomputing the production formula inside the test.

- **Bad:** `expect(calcTotal(items)).toBe(items.reduce((s, i) => s + i.price, 0))`
- **Good:** `expect(calcTotal([{ price: 10 }, { price: 5 }])).toBe(15)`

### Mock drift
Mock **only** at true system boundaries (external HTTP APIs, clock/randomness, or I/O when no local substitute exists). Never mock your own internal classes.

- Base boundary mocks on recorded responses, real types, or documented contracts so they never return shapes the real dependency cannot produce.
- Prefer dependency injection with operation-specific interfaces (e.g. `stripe.createCharge(input)`) over generic `fetch(url, opts)` mocks full of conditionals.
