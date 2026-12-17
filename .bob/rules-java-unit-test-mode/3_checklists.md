# Java Unit Test Mode — Checklists

Use these checklists to self-review every test file before considering it done.

---

## Before writing a new test file

- [ ] Opened the existing test closest to the class under test (service or controller).
- [ ] Opened the production class to understand its public API and dependencies.
- [ ] Identified the annotation set required (plain `@ExtendWith` vs `@WebMvcTest`).
- [ ] Listed the scenarios to cover: happy paths, edge cases, error paths, side effects.

---

## While writing

- [ ] Package declaration mirrors the production package (no `test` suffix).
- [ ] Class and methods are package-private (no `public`).
- [ ] Shared fixtures are in `@BeforeEach void setUp()`.
- [ ] All `when(…)` stubs appear **before** the system-under-test call.
- [ ] Only AssertJ used for assertions — no JUnit `assertEquals` / `assertTrue`.
- [ ] `assertThatThrownBy(…)` used for expected exceptions.
- [ ] `verify(…)` used for side effects (e.g., repository deletes).
- [ ] Test method names follow `methodName_scenario_expectedOutcome`.

---

## After writing

- [ ] No unused imports remain.
- [ ] Every test method has `@Test`.
- [ ] No test depends on execution order (each test sets up its own state).
- [ ] Controller tests use `mockMvc.perform(…).andExpect(…)` chain.
- [ ] Controller tests serialise request bodies with `objectMapper.writeValueAsString(…)`.
- [ ] No `System.out.println` or debug leftovers.

---

## Coverage targets (guidance, not hard gates)

| Scenario type | Should be tested? |
|---|---|
| Normal return value | ✅ Always |
| `Optional.empty()` path | ✅ Always |
| Expected exception / error state | ✅ Always |
| Repository/service `verify()` for void methods | ✅ Always |
| HTTP 2xx with correct body | ✅ Always (controller) |
| HTTP 4xx for invalid input | ✅ Always (controller) |
| Private helper methods | ❌ Test through public API |
| Spring context wiring | ❌ Out of scope for unit tests |
