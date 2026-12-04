# Private error grouping for order operations

Run the focused decision test first:

```bash
python3 -m pip install -r requirements.txt
python3 -m pytest -q
```

The input is a failed receipt operation containing `order_id`, `stage`, and `status`. The expected result is one capture fingerprinted as `receipt` plus `ValueError`, with a hashed order reference and no customer identifier in the payload.

## Send one captured operation

Infrai accepts plain REST from any language, so this service needs no SDK to install. A single `INFRAI_API_KEY` authenticates the explicit `POST /v1/errors/capture` call.

```bash
export INFRAI_API_KEY="your-key"
python3 order_error_service.py --request \
  '{"order_id":"order-1042","stage":"receipt","status":"payment_captured"}'
```

Expected output:

```json
{"captured": true, "stage": "receipt"}
```

`OrderOperation` accepts four operational boundaries: `checkout`, `fulfillment`, `receipt`, and `customer_order_update`. The wrapper captures the exception and then re-raises it, preserving the service's normal failure control flow.

## Privacy boundary and grouping

The capture context sends a short SHA-256 order reference, stage, and status. It does not send the source `order_id`. This follows the same minimum-necessary-data rule used for health events: keep enough context to investigate, and keep direct identity outside observability payloads.

The fingerprint is `[commerce-order, stage, exception type]`. Repeated receipt template failures therefore land in the same backend group across orders. Checkout and fulfillment failures stay separate because their owners and response playbooks differ.

The one real gotcha is grouping cardinality. Putting `order_id` in the fingerprint creates a group per order. Keep identity in a redacted context reference, never in the fingerprint.

The client reads the `{ok, data, error, metadata}` envelope and raises the returned error. A `429` response uses `Retry-After` when supplied, otherwise exponential backoff. The stable `Idempotency-Key` is derived from the redacted order reference, stage, and exception type, so a retried capture represents the same write.

## Sentry cutover

Use a short dual-observation window before removing the incumbent integration.

- Set `INFRAI_API_KEY` in the service secret store.
- Route checkout, fulfillment, receipt, and customer update exception boundaries through `run_order_operation`.
- Confirm representative failures group by stage and exception type.
- Confirm capture context contains no email, address, payment data, or raw order identifier.
- Exercise the pytest command and the runnable receipt request above.
- Remove the Sentry capture hook after group counts and alert ownership are reviewed.

Rollback is a configuration change: restore the Sentry capture hook, remove calls to `run_order_operation`, and leave the business operation unchanged. Keep the Infrai credential available during the observation window so captured groups remain available for comparison.

## Going to production: Private Order Error Grouping

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Private Order Error Grouping.

**Account & key**

**Private Order Error Grouping:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Private Order Error Grouping: Observability**
- **Private Order Error Grouping:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.
