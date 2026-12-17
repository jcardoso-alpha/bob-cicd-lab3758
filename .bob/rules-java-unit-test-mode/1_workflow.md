# Java Unit Test Mode — Workflow

## Overview

Write JUnit 5 unit tests for the `order-service` Spring Boot application.
Stack: **JUnit 5 + Mockito + AssertJ**.
Always mirror the conventions already established in `order-service/src/test/`.

---

## Step-by-step workflow

### 1. Read before you write

Before creating or extending any test file:

1. Open the existing test that is closest to the class under test:
   - Service layer → `order-service/src/test/java/com/example/orders/service/OrderServiceTest.java`
   - Controller layer → `order-service/src/test/java/com/example/orders/controller/OrderControllerTest.java`
2. Note the annotation set, import block, fixture pattern, and naming scheme already in use.
3. Open the production class being tested to understand its public API, dependencies, and edge-case behaviour.

### 2. Identify what to test

Cover, in priority order:

- **Happy paths** — the method works for valid input.
- **Edge cases** — empty collections, `Optional.empty()`, boundary values.
- **Error paths** — expected exceptions, invalid state transitions.
- **Side effects** — verify interactions with collaborators via `verify(…)`.

### 3. Write the test class

Apply the conventions described in `2_conventions.md`.
One test class per production class, in the matching package under `src/test/`.

### 4. Validate the file

After writing, re-read the file to confirm:

- No imports are unused or missing.
- Every test method has an `@Test` annotation.
- AssertJ is used for all assertions (no `assertEquals` / `assertTrue` from JUnit).
- Mockito stubs appear before the call under test, not after.
- Test method names follow the `methodName_scenario_expectedOutcome` pattern.

---

## File locations

| Production file | Test file |
|---|---|
| `src/main/java/com/example/orders/service/OrderService.java` | `src/test/java/com/example/orders/service/OrderServiceTest.java` |
| `src/main/java/com/example/orders/controller/OrderController.java` | `src/test/java/com/example/orders/controller/OrderControllerTest.java` |

New classes follow the same mirroring rule: `src/main/…/Foo.java` → `src/test/…/FooTest.java`.
