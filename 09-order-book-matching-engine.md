# Limit Order Book and Matching Engine

Your task is to build a limit order book and matching engine for a single instrument, in C#. It accepts orders, matches them using price-time priority, publishes trades and market data, and does so correctly and fast. You will prove correctness with invariant and property-based tests, and prove performance with latency and throughput measurements.

The purpose of this project is to show low-latency engineering and precise thinking about state. Exchanges, brokers and trading firms all run matching logic, where a single bug costs money and every microsecond counts. This project shows that you can build something both correct and fast.

The project is scoped to be completed alongside normal work commitments. We are not looking for a full exchange. We are looking for a correct matching core, clean data structures, deterministic behaviour and honest performance numbers.

## Key Features

### 1. Orders and Instruments

- Configure the instrument with a tick size, lot size and price band.
- **Represent prices as integer ticks and quantities as integer lots.** Never use floating point for prices. Explain why in the README.
- Each order has an ID, client ID, side, type, price (where relevant), quantity, time-in-force and a sequence number assigned by the engine.

### 2. Order Types

Support at least:

| Type | Behaviour |
|---|---|
| Limit | Matches what it can at its price or better; the rest rests on the book |
| Market | Matches immediately against the best available prices; any remainder is cancelled, never rested |
| Immediate-or-cancel (IOC) | Limit order whose unfilled part is cancelled immediately |
| Fill-or-kill (FOK) | Fills completely and immediately, or not at all |

And these instructions:

- **Cancel** an order by its ID.
- **Modify** an order. Reducing the quantity keeps the order's time priority. Changing the price, or increasing the quantity, loses priority (the order is treated as a cancel and replace). Document and test this rule.

### 3. Matching Rules

- Price-time priority: the best price matches first. At the same price, the earliest order matches first.
- Trades happen at the price of the resting order.
- An incoming order may fill against several resting orders and several price levels.
- After every operation the book is never crossed: the best bid is always below the best ask.

### 4. Validation and Rejection

Reject with a clear reason code:

- Prices not on the tick grid, or outside the price band
- Quantities that are zero, negative or not a multiple of the lot size
- Duplicate order IDs
- Cancel or modify requests for unknown or already filled orders
- Market orders when the opposite side of the book is empty (or cancel them, depending on a documented rule)

### 5. Self-Trade Prevention

- An incoming order must not trade against a resting order from the same client.
- Implement one documented policy (for example, cancel the resting order, or cancel the incoming order) and test it.

### 6. Output Events

The engine produces a stream of events:

- Order accepted, rejected, cancelled and modified acknowledgements
- Trades (fills) with the buyer and seller order IDs, price, quantity and a trade ID
- Market data: top of book (best bid and ask with sizes), and depth by price level (for example the top 10 levels)

Events are produced in a deterministic order for every input.

### 7. Data Structures

- Price levels kept in sorted order with fast access to the best price (for example a sorted dictionary, or arrays indexed by tick within the price band).
- A first-in-first-out queue of orders at each level, with removal from the middle in constant time (for example an intrusive doubly linked list).
- A dictionary from order ID to order for constant-time cancel and modify.
- State the time complexity of each operation in the README.

### 8. Threading Model

- The matching core is **single-threaded and deterministic**. Orders reach it through a queue (for example `System.Threading.Channels`), so many producers can submit safely while one consumer matches.
- Explain the design choice: why a single writer is both simpler and faster than locking the book.

### 9. Event Log and Replay

- Write every accepted input to an append-only log with its sequence number.
- Replaying the log into a new engine must produce exactly the same book and the same output events. This is how exchanges recover from failure, and it doubles as a powerful test.

### 10. Performance

- Remove allocations from the hot path: pool order objects, reuse buffers, avoid LINQ and boxing.
- Benchmark with BenchmarkDotNet, and measure latency per order with a histogram (for example HdrHistogram).
- Report throughput (orders per second) and latency percentiles (p50, p99, p99.9) for realistic workloads: mostly limit orders and cancels, with some aggressive orders.
- Generate the workloads with a seeded random generator, so results are repeatable.

## Scope Assumptions

- One instrument per engine instance. Several instruments may be supported by running several engines.
- Continuous trading only. Opening and closing auctions are optional.
- No network gateway is required. Orders are submitted in process.
- No persistence beyond the event log.
- No clearing, settlement or risk checks beyond those listed.

## Review Criteria

### GitHub Submission

- One repository, with `.gitignore` present.
- Commits follow the Git standards at the end of this file.
- `main` builds and runs.
- Bonus: tags per milestone and automated builds.

### Documentation

- The README explains the matching rules, order types, priority rules on modify, and the self-trade policy.
- A diagram of the data structures and the threading model.
- A complexity table for each operation.
- A performance page with the benchmark setup, machine specification and results.
- Public types have XML documentation comments.

### Solution Structure

    matching-engine/
    ├── src/
    │   ├── Matching.Core/       orders, price levels, order book, matching, validation
    │   ├── Matching.Engine/     input queue, sequencing, event log, replay, market data
    │   └── Matching.Cli/        load a scenario file and print the book and trades
    ├── tests/
    │   ├── Matching.UnitTests/
    │   └── Matching.PropertyTests/
    ├── benchmarks/
    └── docs/

### SOLID and Design

- Order types are handled by focused strategies or handlers, so a new type (for example iceberg) can be added without rewriting matching.
- Validation rules are separate and composable.
- Output goes through an event publisher interface, so market data, logging and tests can each subscribe.
- The core has no dependency on threading, I/O or time. The engine layer provides them.

### Unit Tests

At a minimum, test:

- A limit order rests when it doesn't cross, and matches when it does
- Price-time priority across several orders at one level and across several levels
- A market order that sweeps several levels, and the trade prices it produces
- IOC partial fills and the cancelled remainder
- FOK all-or-nothing, including the case where it can't fill
- Cancel, and every modify rule (priority kept or lost)
- Each rejection reason
- Self-trade prevention
- Top-of-book and depth after each kind of change
- Replaying the event log reproduces the same book and events

### Property-Based Tests

Use FsCheck or CsCheck to generate random sequences of orders and check that:

- The book is never crossed after any operation
- Quantity is conserved: submitted = filled + resting + cancelled, for every order
- Every trade's price is at or better than both orders' limits
- The engine's results match a simple, slow reference implementation on the same input

## Technical Expectations

- .NET 10
- xUnit, plus FsCheck or CsCheck for property-based tests
- BenchmarkDotNet and a latency histogram
- GitHub Actions CI running all tests. Benchmarks run manually or on a schedule, not as a gate.
- A README with setup, run and test steps

## Optional Enhancements

- Iceberg orders (a hidden quantity that refreshes and loses priority on each refresh)
- Opening and closing auctions with an uncrossing algorithm that maximises executed volume
- A TCP gateway with a simple binary protocol, or a small subset of FIX
- Several instruments with an engine per instrument, each on its own thread
- A market data replay tool that rebuilds a book from historical data
- A C++ version of the core, with the performance compared

## README Must Cover

- Matching rules and order types
- Data structures, complexity and threading model
- How to run the CLI with a scenario file
- How to run the tests and benchmarks
- Performance results and the machine they were measured on
- Assumptions and limitations

## Suggested Build Order

Each step is one branch and one pull request.

1. `chore/solution-setup`: solution, CI, README skeleton
2. `feat/order-model-validation`: ticks, lots and rejections
3. `feat/limit-order-book`: price levels, FIFO queues, order index
4. `feat/limit-matching`: price-time priority matching
5. `feat/market-ioc-fok`: other order types
6. `feat/cancel-modify`: cancel and modify with priority rules
7. `feat/self-trade-prevention`: policy and tests
8. `feat/market-data-events`: trades, top of book and depth
9. `feat/sequenced-engine`: input channel and single-writer loop
10. `feat/event-log-replay`: append-only log and deterministic replay
11. `test/property-based-invariants`: generated scenarios and reference model
12. `perf/allocation-free-matching`: pooling and benchmarks
13. `docs/performance-report`: results and design write-up

## Summary

A successful project is a matching engine you can trust under any sequence of orders, with performance you can measure and reproduce. Correct, deterministic matching backed by invariant tests matters more than the number of order types or a headline throughput figure.

---

# Git history and commit standards

Follow these when drafting commit messages, branch names and PR descriptions.

## Who commits

Claude never commits, stages, pushes or opens PRs. The user does that. When asked, Claude drafts the commit message and PR description, and the user uses them.

## Branching

- Every change gets its own branch cut from `development`. Never work directly on `development`, `staging` or `main`.
- Branch names are `<type>/<kebab-case-summary>`, using the same types as commits: `feat/limit-matching`, `fix/modify-priority-loss`, `chore/readme-ci`.
- Benchmark-only work is prefixed `bench-` (`chore/bench-cancel-heavy-workload`). Engine work has no prefix.
- Check `git branch --show-current` and `git status` before starting work.
- One feature or fix per branch, merged by pull request into `development`.

## Commit messages

Conventional Commits, with one commit per branch for most work.

    <type>[(scope)]: <summary>

- **Types in use:** `feat`, `fix`, `perf`, `chore`, `test`, `docs`.
- **Scope** is optional. The only scope in use is `bench`, for benchmark-only changes: `chore(bench): add a cancel-heavy workload`. Leave it off for engine changes.
- **Summary:** imperative mood, lowercase after the colon, no trailing full stop. Describe the outcome, not the files touched. Aim for 72 characters or fewer, and don't let it get truncated.
  - Good: `feat: match limit orders by price-time priority`
  - Good: `fix: keep time priority when an order's quantity is reduced`
  - Avoid: a leading space, or an ellipsis from a cut-off subject.
- **Body:** required for every `perf:` commit, with before and after throughput and latency percentiles, and the machine they were measured on. A change to matching behaviour describes the old and new rule.

## Pull requests

- Merge with a merge commit (`Merge pull request #N from <owner>/<branch>`), so history stays one commit per branch plus its merge. Don't squash or rebase merged branches.
- The PR title is the commit summary.
- For anything larger than a small fix, the description has these sections:
  - **Summary:** what and why, in a few sentences.
  - **Changes:** grouped bullets.
  - **Tests:** what was added, the pass count, and the number of generated property-test cases.
  - **Matching behaviour:** any change to matching, priority or rejection rules.
  - **Benchmarks:** before and after figures, where relevant.
  - **How to verify:** the commands and scenario files to run.
  - **Notes:** caveats, what wasn't tested, and decisions the reviewer should know about.
- Be honest in Notes. Say what was not measured, for example behaviour under contention from many producer threads.

## Tags

- Tag each milestone with semantic versioning on `main`: `v0.1.0` (limit matching), `v0.2.0` (all order types, cancel and modify), `v1.0.0` (sequenced engine, replay, invariant tests and performance report).

## History hygiene

- Don't commit secrets, `.env` files, large generated workloads, raw BenchmarkDotNet artefacts or build output. `.gitignore` must stay in place.
- Don't rewrite history on shared branches.
- `main` must always build and run. CI (`.github/workflows/ci.yml`) builds and tests the whole solution on every push and PR.
