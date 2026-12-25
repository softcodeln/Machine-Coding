# Machine Coding & Low-Level Design (LLD)

Notes, cheat sheets and worked case studies for **machine coding** and **low-level design** interviews. Each case study follows the same step-by-step method, from understanding the problem to the class diagram and schema. Where there is code, it shows how each design pattern is used.

---

## 📂 Repository Structure

```
Machine-Coding/
├── IMP-Point-LLD.txt                    # Method for solving any LLD problem + how to make patterns visible
├── SOLID_cheatsheet.md                  # SOLID principles with violations & fixes (Java)
├── Http_status_codes_cheatsheet.txt     # HTTP status codes for HLD/LLD interviews
├── PublisherSubscriberSystem-LLD.txt    # Case study: Pub-Sub message broker (design)
└── ParkingLot/                          # Case study: Parking Lot (design + Java implementation)
    ├── LLD.md                           # Full write-up: requirements → class diagram → schema
    ├── Parking-Lot-class-diagram.drawio.html
    ├── Parking-Lot-Schema.drawio.html
    └── src/                             # Spring Boot / Java 21 source and tests
```

---

## 🧭 The LLD Method

Every case study in this repo uses the same steps (details in [`IMP-Point-LLD.txt`](IMP-Point-LLD.txt)):

1. **Understand the problem statement**
2. **Gather requirements**
3. **Clarify requirements**: scope, actors, counts/cardinalities, business rules, states, edge cases, concurrency expectations, extensibility
4. **Class diagram**: entities, the relationships between them, and the design patterns used
5. **Schema design**: tables, primary and foreign keys, attributes, cardinalities

> In the clarification step, list the edge cases and decide how the system should behave in each (ask, or state an assumption). Solve them later, in the design.

---

## 📚 Case Studies

| # | Problem | Design Patterns | Artifacts |
|---|---------|-----------------|-----------|
| 1 | [Parking Lot](ParkingLot/LLD.md) | Strategy (spot assignment, pricing, payment), Adapter (payment gateways), Repository | Design doc, class diagram, schema diagram, Java code, tests |
| 2 | [Publisher–Subscriber System](PublisherSubscriberSystem-LLD.txt) | Observer, Facade | Design doc and class diagram |

### 🅿️ Parking Lot

A system with several floors and several entry and exit gates. Employees issue tickets at the entry gate and collect payment at the exit gate.

**Key rules**
- A vehicle parks only in a spot of its own type (Bike or Car).
- The system assigns the free spot nearest to the entry gate.
- The fee is an hourly rate per vehicle type, and a partial hour counts as a full hour.
- A spot becomes free only after the payment succeeds.
- A vehicle can't have two active tickets at the same time.
- Two gates must never assign the same spot at the same time.

**Patterns in the code**
| Pattern | Where |
|---------|-------|
| Strategy | `SpotAssignment` → `NearestSpotAssignment`, `PricingStrategy` → `HourlyPricing` |
| Strategy | `Payment` → `CashPayment`, `CardPayment`, `UpiPayment` |
| Adapter | `PaymentGateway` ← `StripeGatewayAdapter` / `RazorpayGatewayAdapter`, which wrap the third-party gateways |
| Repository | In-memory repositories, thread-safe through `ConcurrentHashMap` and `synchronized` writes |

**Package layout** (`com.lucky.parkinglot`)
```
model/       Domain entities: ParkingLot, Floor, Spot, Gate, Ticket, Vehicle, Customer, Employee
enums/       SpotStatus, TicketStatus, VehicleType, GateType
service/     ParkingService: park and exit flows
strategy/    Spot-assignment and pricing strategies
payment/     Payment modes
gateway/     Payment-gateway adapters
repository/  In-memory repositories
exception/   NoSpotAvailableException, ActiveTicketExistsException, TicketNotFoundException
demo/        ParkingLotDemo: runnable end-to-end example
```

### 📨 Publisher–Subscriber System

A message broker. Publishers publish messages to topics. Every subscriber to a topic receives every message in order and keeps track of its own read position (offset).

- **At-least-once** delivery
- Messages are ordered within a topic, but not across publishers
- The `Broker` is the **Facade** and the Observer subject, and each `Subscriber` is an **Observer**

---

## 📝 Cheat Sheets

- **[SOLID Principles](SOLID_cheatsheet.md)**: each principle with its definition, a code smell, a violation and a fix, in Java
- **[HTTP Status Codes](Http_status_codes_cheatsheet.txt)**: status codes grouped by class and by who is at fault, with tips for API design
- **[LLD Important Points](IMP-Point-LLD.txt)**: a template for the clarification step, plus how to make creational, structural and behavioral patterns clear in a design

---

## 🚀 Running the Parking Lot Project

**Prerequisites:** JDK 21. Maven is not needed, because the project includes the Maven wrapper.

```bash
cd ParkingLot

# Run the tests
./mvnw test

# Build the project
./mvnw clean package
```

To try the end-to-end flow, run `com.lucky.parkinglot.demo.ParkingLotDemo` from your IDE. It sets up a parking lot, parks vehicles, and processes exits and payments.

**Tech stack:** Java 21 · Spring Boot 4 · Lombok · JUnit · Maven

---

## 🛣️ Roadmap

Ideas for more case studies:
- [ ] Elevator System
- [ ] BookMyShow / Movie Ticket Booking
- [ ] Splitwise
- [ ] Rate Limiter
- [ ] LRU Cache

---

## 🤝 Contributing

Suggestions and new case studies are welcome. Open an issue or a pull request. Please write new case studies with the same five-step method so the repo stays consistent.

---

⭐ If this repo helps you prepare, please give it a star!
