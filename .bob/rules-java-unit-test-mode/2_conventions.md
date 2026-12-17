# Java Unit Test Mode — Conventions

These conventions are extracted directly from the existing tests in this repository.
Deviate only when the production code genuinely requires it, and document why.

---

## Annotations

### Service / plain-unit tests
```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderService orderService;
}
```

### Controller / slice tests
```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private OrderService orderService;

    @Autowired
    private ObjectMapper objectMapper;
}
```

---

## Fixture setup

Shared fixtures go in a `@BeforeEach setUp()` method.
Each test that needs a slightly different state mutates the shared fixture inline (e.g. `testOrder.setStatus("DELIVERED")`).

```java
private Order testOrder;

@BeforeEach
void setUp() {
    testOrder = new Order();
    testOrder.setId(1L);
    testOrder.setCustomerName("John Doe");
    testOrder.setProduct("Widget");
    testOrder.setAmount(new BigDecimal("29.99"));
    testOrder.setStatus("PENDING");
}
```

---

## Mocking style

Use **static Mockito imports** — never `Mockito.when(…)` with the qualifier.

```java
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;
```

Stubs go **before** the call under test:

```java
when(orderRepository.findById(1L)).thenReturn(Optional.of(testOrder));
Optional<Order> result = orderService.getOrderById(1L);  // act
```

Use `any(T.class)` for arguments you don't need to match precisely.
Use exact values (`1L`, `"PENDING"`) when the precise argument matters.

---

## Assertion library — AssertJ only

**Never use** `assertEquals`, `assertTrue`, `assertNull`, or any other JUnit 5 assertion.

```java
import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
```

Preferred patterns:

```java
// Presence / value
assertThat(result).isPresent();
assertThat(result.get().getProduct()).isEqualTo("Widget");

// Collection size
assertThat(orders).hasSize(1);

// Exception
assertThatThrownBy(() -> orderService.updateOrderStatus(1L, "DELIVERED"))
        .isInstanceOf(IllegalStateException.class)
        .hasMessageContaining("Cannot transition from PENDING to DELIVERED");
```

---

## Test method naming

Pattern: **`methodName_scenario_expectedOutcome`**

```
getAllOrders_returnsAllOrders
getOrderById_existingId_returnsOrder
getOrderById_nonExistingId_returnsEmpty
createOrder_missingFields_returns400
updateOrderStatus_invalidTransition_throwsException
deleteOrder_callsRepository
```

Rules:
- **camelCase**, no underscores within a segment.
- Scenario and outcome are concise — aim for ≤ 5 words total after the method name.
- For controller tests that check HTTP status, include the numeric code: `returns201`, `returns404`.

---

## Controller test HTTP verbs

Use the static MockMvc builder imports:

```java
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;
```

Pattern:
```java
mockMvc.perform(get("/api/orders/1"))
        .andExpect(status().isOk())
        .andExpect(jsonPath("$.customerName").value("Jane"));
```

Serialise request bodies with the autowired `ObjectMapper`:
```java
.content(objectMapper.writeValueAsString(order))
```

---

## Package declaration

Always mirror the production package:
```java
// production: com.example.orders.service
// test:
package com.example.orders.service;
```

No `test` suffix on the package — only the class name carries `Test`.

---

## Class visibility

Test classes and methods are **package-private** (no `public` modifier), matching the existing style:

```java
class OrderServiceTest {        // ✅  package-private
    @Test
    void getAllOrders_…() {     // ✅  package-private
```
