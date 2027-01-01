# Case study: cross-product event contract isolation

## Problem

The monorepo contains an Enterprise AI Copilot and Visual Quality Gate that
share infrastructure and ERP-facing concepts. The failure risk is a shared
schema or event causing one product to mutate another product's state.

## Contract boundary

```text
copilot events -> versioned shared contract -> copilot consumer
quality events -> versioned shared contract -> quality consumer
                    |
                    +-> contract compatibility tests
                    +-> outbox/reconcile evidence
```

The case is to prove that duplicate/out-of-order events and one product outage
cannot cross into the other product's mutation path.

## Evidence boundary

Existing repository documentation includes deployment, network, and service
placement reports. This checkpoint does not treat those reports as proof of
cross-product isolation. No live broker, ERP, or cloud deployment was used.
