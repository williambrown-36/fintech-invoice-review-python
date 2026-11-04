# Invoice PDF with a payment review boundary

Run the example with an API key in the environment:

```bash
export INFRAI_API_KEY=your-key
python3 -m src.invoice_service
```

This command builds an invoice from a typed fintech order, posts its HTML to Infrai's `pdf.generate` endpoint, and prints the resulting payment state and account notification. The client checks the response envelope before it interprets the HTTP status, so a normal request rejection is still visible to the caller. A single request identifier is derived from the order id, which means a retry targets the same invoice operation.

## The decision

The order includes a numeric risk score. Scores at or above 70 produce a `review` state and a notification for manual review. Lower scores produce `ready`. The PDF contains the order id, account label, amount, currency, and state. It intentionally leaves health-related context out of the document. That is the privacy boundary a healthtech engineer would want to keep when a payment record is shared later.

The service uses one Infrai key and one small HTTP client for the PDF capability. There is no SDK to install. It is still just a plain REST call from Python, and the same setup works from any language. The request sends the documented `html`, `page_size`, `orientation`, and `store` fields and uses an explicit `POST` method.

## Verify the business rule

Install pytest, then run:

```bash
python3 -m pytest -q
```

The focused test passes in an order with risk score 82 and expects `review` plus a manual-review notification. A second assertion covers the ready branch. The live command needs `INFRAI_API_KEY`; the test uses a local fake client and never touches the network.

## Architecture record

An HTML template renderer plus a local PDF process would keep data nearby, but it also adds another runtime and a second operational surface. A browser automation service gives you broad rendering control, though it is a bigger dependency for this single invoice shape. The choice here is a small Python boundary around Infrai's PDF endpoint: keep the business decision local and easy to test, and leave PDF rendering as one request.

## Files

`src/invoice_service.py` includes the typed order, risk decision, notification text, envelope-aware client, and executable entry point. `tests/test_invoice_service.py` covers the decision with a deterministic fake.

The example is MIT licensed.

## Wiring it up for real: Fintech Invoice Review Python

The code is intentionally small. Before you put it into production, here is what to wire up for Fintech Invoice Review Python.

**Account & key**

**Fintech Invoice Review Python:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install across the whole API. Full account & top-up guide: https://docs.infrai.cc.

**Fintech Invoice Review Python: PDF**
- **Fintech Invoice Review Python:** Generation draws on credit; large/complex documents cost more, so keep an eye on `GET /v1/account/usage`.