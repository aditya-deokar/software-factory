# SOLID principles

Five principles for code that can change without breaking. Use them to name
a smell and pick a refactor, not as a checklist to satisfy. Each section
gives the signal that a principle is being broken, the fix, and the point
where applying it makes things worse.

## S: Single Responsibility

A module has one reason to change, meaning one group of people or one kind
of decision that would make you edit it.

**Signals**

- A class name with "Manager", "Handler", "Processor", or "Utils" that does
  several unrelated things.
- One file imports the ORM, the mailer, the HTTP framework, and the payment
  SDK.
- A change to email wording and a change to pricing both edit the same
  method.
- Tests for one behaviour need five mocks unrelated to it.

**Before**

```ts
class OrderService {
  async placeOrder(req: Request, res: Response) {
    if (!req.body.items?.length) return res.status(400).json({ error: "empty" });
    const total = req.body.items.reduce((s, i) => s + i.price * i.qty, 0);
    const { rows } = await pool.query(
      "INSERT INTO orders (user_id, total) VALUES ($1, $2) RETURNING id",
      [req.user.id, total],
    );
    await mailer.send(req.user.email, `Order ${rows[0].id} placed`);
    res.status(201).json({ id: rows[0].id });
  }
}
```

Four reasons to change: HTTP shape, pricing, SQL, email.

**After**

```ts
// controller: HTTP only
async function placeOrder(req: Request, res: Response) {
  const input = PlaceOrderInput.parse(req.body);
  const order = await orders.place(req.user.id, input.items);
  res.status(201).json({ data: { id: order.id } });
}

// service: the business rule and the order of steps
class OrderService {
  constructor(private repo: OrderRepository, private notify: OrderNotifier) {}
  async place(userId: string, items: LineItem[]) {
    if (items.length === 0) throw new ValidationError("ORDER_EMPTY", "Order has no items");
    const order = await this.repo.create({ userId, total: priceOf(items), items });
    await this.notify.placed(order);
    return order;
  }
}
```

**Do not**: split a 40-line cohesive class into five 8-line classes because
it "does validation and saving". Cohesion is the goal; tiny classes are not.

## O: Open/Closed

Add behaviour by adding code, not by editing a growing conditional.

**Signal**: a `switch (provider)` or `if (type === ...)` chain that grows with
every new provider, repeated in several places.

```ts
// Before: every new provider edits this function and its siblings
async function charge(provider: string, amount: Money) {
  if (provider === "stripe") { /* ... */ }
  else if (provider === "razorpay") { /* ... */ }
}

// After: strategy plus a registry built in the composition root
interface PaymentGateway {
  charge(amount: Money, ref: string): Promise<ChargeResult>;
}
const gateways: Record<ProviderId, PaymentGateway> = {
  stripe: new StripeGateway(config.stripe),
  razorpay: new RazorpayGateway(config.razorpay),
};
```

Adding a provider is a new class and one registry line.

**Do not**: build a plugin system for two cases that have never changed. One
`if` with two branches is fine. Introduce the strategy at the third variant,
or when the branch is duplicated across files.

## L: Liskov Substitution

Any implementation of a contract can stand in for any other without the
caller noticing.

**Signals**

- Callers check `instanceof` or a type flag before calling a method.
- An implementation throws `NotImplemented` for part of the interface.
- An in-memory repository returns results in a different order, ignores a
  filter, or never throws the conflict error the real one throws, so tests
  pass and production fails.

**Rules for implementations**

- Accept at least what the contract accepts. Do not add preconditions
  ("this adapter only works for amounts under 10,000").
- Return at least what it promises. Do not weaken postconditions (returning
  `null` where the contract says it throws `NotFoundError`).
- Throw only the errors the contract names.

Run one shared contract test suite against every implementation of an
interface, including the fake. See `testing-and-fitness.md`.

## I: Interface Segregation

Callers depend only on the methods they use.

**Signal**: a `UserRepository` with 25 methods that every service imports,
or a fake that has to stub 20 methods to test one.

```ts
// Consumers declare what they need
interface FindsUsers { findById(id: string): Promise<User | null>; }
interface SavesUsers { save(user: User): Promise<void>; }

class PasswordResetService {
  constructor(private users: FindsUsers & SavesUsers, private tokens: ResetTokens) {}
}
```

One class can still implement both. The point is that the consumer's
dependency is narrow, which makes its tests and its coupling small.

**Do not**: create an interface per method across the whole codebase. Split
where consumers really differ.

## D: Dependency Inversion

Business policy does not depend on infrastructure detail. Both depend on a
contract that the policy side owns.

```text
Without DIP                       With DIP
OrderService ──> Prisma           OrderService ──> OrderRepository (interface, owned by orders)
                                  PrismaOrderRepository ──implements──> OrderRepository
```

The interface lives next to the service that uses it, not next to the
database code. That is what "inversion" means: the low-level module now
depends on the high-level module's contract.

**Dependency Inversion is not Dependency Injection.** Inversion is the
direction of the source dependency. Injection is how an instance reaches its
user (a constructor argument). You can inject a concrete Prisma client and
have no inversion, and you can have inversion wired by hand with no
container. See `dependency-injection.md`.

**Apply it where it pays**: payment gateways, email and SMS providers, file
storage, external APIs, clocks and id generators in tested logic, and the
database when business logic is complex enough to test without it.

**Skip it where it does not**: a thin CRUD service whose only logic is the
query. An interface with one implementation and no test that uses a second
is ceremony.

## Reading a codebase through SOLID

| Observation | Principle | Usual move |
|---|---|---|
| 800-line service touching six concerns | SRP | Split by reason to change, keep cohesive pieces together |
| Provider `switch` copied in three files | OCP | Strategy behind an interface, registry in the composition root |
| `instanceof` checks before calling a method | LSP | Fix the contract or stop pretending the types are interchangeable |
| Fake needs 20 stubs to test one thing | ISP | Narrow consumer-side interface |
| Service imports the ORM client and the SDK directly | DIP | Port owned by the service, adapter in infrastructure, if tests or swaps justify it |

## Checks

- An audit names the principle, the file, and the concrete cost. "Violates
  SRP" alone is not a finding.
- Every new interface has either two implementations or a test that uses a
  fake through it. Otherwise inline it.
