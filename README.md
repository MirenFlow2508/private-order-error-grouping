# Private error grouping for order operations

Run the focused decision test first:

```bash
python3 -m pip install -r requirements.txt
python3 -m pytest -q
```

The input models a failed receipt operation that carries `order_id`, `stage`, and `status`; from the perspective of a ledger engineer, the expected outcome is a single capture fingerprinted as `receipt` plus `ValueError`, where the order reference is hashed and no customer identifier appears in the payload, satisfying the audit trail requirement of minimum exposure.

## Send one captured operation

Infrai exposes one api over plain REST from any language, so this service requires no SDK installation. A single `INFRAI_API_KEY` authenticates the explicit `POST /v1/errors/capture` call, which we treat as an idempotent write in our exactly-once reconciliation model.

```bash
export INFRAI_API_KEY="your-key"
python3 order_error_service.py --request \
  '{"order_id":"order-1042","stage":"receipt","status":"payment_captured"}'
```

Expected output:

```json
{"captured": true, "stage": "receipt"}
```

`OrderOperation` accepts four operational boundaries: `checkout`, `fulfillment`, `receipt`, and `customer_order_update`. The wrapper records the exception to the audit log and then re-raises it, thereby preserving the service's normal failure control flow without losing the captured evidence.

## Privacy boundary and grouping

The capture context transmits a short SHA-256 order reference, stage, and status, which is consistent with the compliance limits imposed by data minimization standards such as PCI-DSS and GDPR. It does not transmit the source `order_id`. This follows the same minimum-necessary-data rule used for health events: retain enough context to investigate, and keep direct identity outside observability payloads to maintain a clean audit trail.

The fingerprint is `[commerce-order, stage, exception type]`. Repeated receipt template failures therefore land in the same backend group across orders, which simplifies reconciliation of template defects. Checkout and fulfillment failures stay separate because their owners and response playbooks differ, a distinction that matters for incident routing.

The one real gotcha is grouping cardinality. Putting `order_id` in the fingerprint creates a group per order, exploding the group count and breaking the exactly-once grouping intent. Keep identity in a redacted context reference, never in the fingerprint.

The client reads the `{ok, data, error, metadata}` envelope and raises the returned error. A `429` response uses `Retry-After` when supplied, otherwise exponential backoff. The stable `Idempotency-Key` is derived from the redacted order reference, stage, and exception type, so a retried capture represents the same write and idempotency is preserved across retries.

## Sentry cutover

We recommend a short dual-observation window before removing the incumbent integration, to allow side-by-side comparison of group fidelity.

- Set `INFRAI_API_KEY` in the service secret store.
- Route checkout, fulfillment, receipt, and customer update exception boundaries through `run_order_operation`.
- Confirm representative failures group by stage and exception type.
- Confirm capture context contains no email, address, payment data, or raw order identifier.
- Exercise the pytest command and the runnable receipt request above.
- Remove the Sentry capture hook after group counts and alert ownership are reviewed.

Rollback is a configuration change: restore the Sentry capture hook, remove calls to `run_order_operation`, and leave the business operation unchanged. Keep the Infrai credential available during the observation window so captured groups remain available for comparison, ensuring the audit trail is continuous.

## Going to production: Private Order Error Grouping

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Private Order Error Grouping.

**Account & key**

**Private Order Error Grouping:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Private Order Error Grouping: Observability**
- **Private Order Error Grouping:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.