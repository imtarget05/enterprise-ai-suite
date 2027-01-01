# Interview guide

## One-minute answer

The suite has two products in one monorepo, so monorepo convenience can hide
cross-domain mutation. I would version the event contracts, isolate consumers,
and use compatibility tests plus outbox/reconciliation checks. A broker outage
or duplicate must not let one product drive the other's state.

## Questions

- Why use a shared contract? It defines a compatibility boundary, not shared
  authority or mutation.
- What failure is critical? Duplicate/out-of-order delivery or product outage
  that crosses the bounded context.
- What is not proven? Live Redpanda/RabbitMQ/ERP behavior, cloud availability,
  and the documented latency/accuracy claims.
