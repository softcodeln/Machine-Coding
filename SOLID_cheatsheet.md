# SOLID Principles — LLD Interview Cheat Sheet

The five principles of object-oriented design. Goal: code that is easy to extend, test, and maintain.

---

## S — Single Responsibility Principle (SRP)

**Definition:** A class should have only **one reason to change** — it should answer to a single actor/stakeholder.

**Smell:** One class mixes unrelated jobs (e.g. business logic + DB access + email).

**Ask yourself:** *"Who would request a change to this class?"* If two different people/teams can force edits, it's doing two jobs.

**Violation:**
```java
class Report {
    void generateReport() { ... }  // reporting team owns this
    void saveToDB()       { ... }  // infra team owns this
    void sendEmail()      { ... }  // notification team owns this
}
```

**Fix:** Split into `ReportGenerator`, `ReportRepository`, `EmailSender`.

---

## O — Open/Closed Principle (OCP)

**Definition:** Software should be **open for extension, closed for modification** — add new behavior by adding new code, not editing tested code.

**Smell:** Adding a new type forces you to edit a `switch`/`if-else` in existing code.

**Violation:**
```java
class PaymentProcessor {
    void pay(String type) {
        if (type.equals("card")) { ... }
        else if (type.equals("upi")) { ... }   // must edit this for every new type
    }
}
```

**Fix:** Define a `PaymentMethod` interface with `pay()`; each type is its own class.
```java
interface PaymentMethod { void pay(); }
class CardPayment implements PaymentMethod { public void pay() { ... } }
class UpiPayment  implements PaymentMethod { public void pay() { ... } }

class PaymentProcessor {
    void process(PaymentMethod m) { m.pay(); }  // new payment = new class, zero edits
}
```

---

## L — Liskov Substitution Principle (LSP)

**Definition:** A subclass must be **substitutable for its base type without breaking correctness** — it must honor the base type's contract.

**Smell:** A subclass throws, returns wrong results, or weakens a guarantee the base type promised.

**Key point:** It's about the **behavioral contract**, not just method signatures compiling.

**Rectangle/Square (the classic):** `Square extends Rectangle`. But `Square` must keep width == height, so `setWidth(5)` silently also changes height — breaking any code that relied on Rectangle's independent setters. Square is **not** safely substitutable → LSP violation. (It is **not** about the area formula.)

**Bird example:**
```java
class Ostrich implements Bird {
    public void fly() { throw new UnsupportedOperationException(); } // breaks contract
}
```
Client code written against `Bird` assumes `fly()` works; `Ostrich` weakens that guarantee → violation.

---

## I — Interface Segregation Principle (ISP)

**Definition:** **Clients should not be forced to depend on methods they don't use.** Prefer many small, role-specific interfaces over one fat interface.

**Smell:** A class implements an interface but leaves methods empty or throws for ones it can't support. (Not simply "too many methods" — a big interface is fine if *every* client uses all of it.)

**Violation:**
```java
interface Bird { void fly(); void eat(); }   // Ostrich forced to implement fly()
```

**Fix:** Keep common behavior in a base interface; pull optional capability out.
```java
interface Bird    { void eat(); }   // every bird
interface Flyable { void fly(); }   // only fliers

class Sparrow implements Bird, Flyable { ... }
class Ostrich implements Bird { ... }   // just doesn't implement Flyable
```
> Never define an interface by what something *can't* do (no `NonFlyable`). Absence of the capability is the design.

---

## D — Dependency Inversion Principle (DIP)

**Definition:**
- **High-level module** = contains business/policy logic (e.g. `OrderService`).
- **Low-level module** = does the detailed work (e.g. `MySQLDatabase`, `StripeGateway`).
- **Rule:** High-level must not depend on low-level. **Both depend on abstractions**, and abstractions must not depend on details.

**Two things to get right:**
1. Depend on an **abstraction (interface)**, not a concrete class.
2. **Inject** the dependency (via constructor) — don't `new` it inside the class.

**Violation:**
```java
class NotificationService {
    private EmailSender sender = new EmailSender();  // concrete + instantiated internally
}
```

**Fix:**
```java
class NotificationService {
    private final MessageSender sender;              // abstraction
    NotificationService(MessageSender sender) {      // injected — caller picks Email/SMS/Push
        this.sender = sender;
    }
    void notifyUser(String msg) { sender.send(msg); }
}
```

**Notes:**
- The high-level module holds a **HAS-A reference to the abstraction** — HAS-A is the *mechanism*; DIP is the rule about *what type* it points to.
- HAS-A does **not** define which module is high vs low — level of abstraction / who owns the policy does.
- The **high-level module owns/defines the interface** (shaped by what it needs). The low-level implementation conforms to it. That reversal of the dependency direction is the "inversion" in DIP.

---

## 30-Second Recap Table

| | Principle | One-line smell | Fix |
|---|---|---|---|
| **S** | Single Responsibility | Class has >1 reason to change | Split by actor |
| **O** | Open/Closed | New type → edit existing code | Interface + polymorphism |
| **L** | Liskov Substitution | Subclass breaks base's contract | Fix hierarchy / don't inherit |
| **I** | Interface Segregation | Client forced into unused methods | Small role-specific interfaces |
| **D** | Dependency Inversion | Depends on concrete + `new`s it | Depend on abstraction + inject |

> **Insight:** SOLID fixes cascade. Fixing the ISP violation on `Ostrich` (stop forcing `fly()`) also removes the LSP violation. Good design compounds.
