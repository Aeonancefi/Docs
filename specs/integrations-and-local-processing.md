# Integrations and local processing

## Integration principles

External systems are adapters behind stable internal contracts. The ledger and workflows must not depend on a single provider's transport or payload shape.

Every integration must define authentication, permissions, source identifiers, event semantics, retry behavior, rate limits, failure handling, and test fixtures. Persist raw events before acknowledging external delivery.

## Monobank

- Receive card/account events through a lightweight publicly reachable webhook/API collector.
- Persist each event durably before acknowledging delivery.
- Normalize source payloads through an integration adapter.
- Preserve raw payload/provenance separately from the canonical ledger.
- Use stable event IDs and idempotency so duplicate deliveries cannot create duplicate operations.
- Handle delayed, repeated, out-of-order, and corrected events.
- Never initiate transfers or other financial actions.

### Personal API fields and classification limits

The current official [Monobank personal API documentation](https://api.monobank.ua/docs/index.html) describes the personal statement item fields as transaction ID, timestamp, description, MCC and original MCC, hold state, amount, operation amount, currency code, commission/cashback, balance, comment, receipt ID, invoice ID, and optional counterparty EDRPOU/IBAN/name. The personal transaction schema does **not** document a stable merchant ID or a product basket. Use the statement item's stable `id` for transaction deduplication; preserve MCC and original MCC separately.

MCC is a merchant-category hint, not a product classifier. It may support a high-confidence mapping for a narrowly defined merchant type, but it cannot split a mixed supermarket purchase into groceries, medicine, and household supplies. Description/counterparty text is useful evidence, not a guaranteed merchant identity. Do not assume that the personal API's `receiptId` or `invoiceId` exposes receipt line items through the personal statement endpoint.

Do not confuse the personal API with Monobank's acquiring API. Acquiring endpoints such as `GET /api/merchant/details` identify the API user's own merchant account; the acquiring statement's optional `code` identifies a submerchant terminal in that merchant's acquiring setup. These are not a general lookup service for merchants where the household cardholder made purchases. Acquiring invoice payloads may contain a `basketOrder` when the merchant supplied it, but that is information about payments processed by that merchant integration, not a basket attached to arbitrary personal-card transactions.

The personal API documents a webhook carrying a `StatementItem` event. It requires HTTP 200 validation and expects a response within five seconds; unsuccessful delivery is retried after 60 and 600 seconds, after which the webhook is disabled. The statement endpoint supports reconciliation for at most 31 days plus one hour and is rate-limited to one request per 60 seconds. Therefore, persist webhook events before acknowledging them, deduplicate by statement item ID, monitor webhook configuration, and periodically reconcile from statements within the documented limits. Treat inbound webhook payloads as untrusted until reconciled; use an unguessable endpoint, request limits, and PC-side statement verification before final ledger commitment. The webhook is a delivery mechanism, not a signed proof of transaction authenticity.

The public currency endpoint provides indicative exchange rates, not item categorization. Keep currency conversion separate from merchant/category inference.

Official references: [Personal API](https://api.monobank.ua/docs/index.html), [Acquiring API](https://api.monobank.ua/docs/acquiring.html).

Verify webhook authentication/signature support and use it where available. Validate timestamps and replay windows, reject malformed payloads, and keep an idempotent event ledger. Where event delivery is incomplete or unavailable, define a bounded statement/polling reconciliation path if the provider supports it. Reconcile pending card events with later posted events and provider balance/statement data; do not assume webhook events alone are a complete accounting statement.



## Silpo digital receipts

Retrieve digital receipts and item-level purchase information through either the official Silpo MCP connection or a direct API/client integration.

These are alternative adapters behind one stable interface. Choose based on verified availability, authentication, terms, reliability, data completeness, and maintainability. Do not make other components depend on one transport.

Preserve source receipt IDs and raw evidence. Reconcile digital receipts against existing card/cash purchases rather than creating duplicates.

## Telegram sources and evidence

- Telethon user-account client is the owner-authenticated client.
- A separate Telegram Bot API bot handles automated prompts and clarification workflows.
- Verify sender identity and authorization for every command, reply, and answer using Telegram numeric user IDs, not display names or usernames alone.
- Both household members interact with the bot in the shared group. Do not require separate private bot conversations for the normal workflow.
- The Telethon client operates only under the owner's authorized account and within Telegram's applicable API rules. Keep its broader account authority isolated from the Bot API bot.
- Attribute every user action to the authenticated household member; never infer the actor from message text.
- Use message/reply relationships to associate receipt photos and explanations with operations.
- Handle Bot API `edited_message` updates: identify the original message by chat ID and message ID, persist the new version, and reprocess the affected transaction idempotently. A newer edit supersedes the prior content; delayed or duplicate updates must not roll the answer back.
- The Bot API documents edited-message updates but does not provide a general group-message deletion update. Do not assume deletion notifications are available to the bot. Verify whether the owner Telethon session can reliably observe deletion events in the actual group before promising delete-to-retract behavior; otherwise, edit the reply to withdraw its content.
- Duplicate updates and repeated replies must be idempotent.
- Keep Telegram session files and bot tokens separate and protected.

## Receipt OCR and parsing

The laptop has a 4 GB RAM constraint for local models. Treat this as a hard deployment constraint to benchmark, not as an assumption that every candidate will fit.

Use a staged pipeline:

`image preprocessing → compact OCR → deterministic receipt parser → arithmetic/consistency checks → optional LLM interpretation`

Extract where present:
- Merchant and location.
- Receipt date/time.
- Currency and grand total.
- Taxes, discounts, and tips.
- Item descriptions, quantities, unit prices, and line totals.

Validate totals and flag discrepancies. Preserve the original image and OCR output as evidence under the retention/access policy. Use de-identified fixtures for tests.

Deduplicate identical uploads using content hashes while still allowing the same receipt image to be deliberately linked to multiple relevant records when reviewed. Support multi-page/long receipts, image rotation/cropping, poor lighting, and duplicate/near-duplicate images. Treat QR codes, barcodes, and embedded text as untrusted data; do not follow embedded links or execute content.

Validate totals and flag discrepancies. Preserve the original image and OCR output as evidence under the retention/access policy. Use de-identified fixtures for tests.

## Initial model candidates

These are candidates to benchmark, not implementation commitments.

| Component | Candidate | Evaluation notes |
|---|---|---|
| OCR recognition | [PaddleOCR PP-OCRv5 East Slavic](https://www.paddleocr.ai/main/en/version3.x/algorithm/PP-OCRv5/PP-OCRv5_multi_languages.html) | Ukrainian, Russian, Belarusian, and English support; pair with compatible detection. |
| OCR recognition | [PP-OCRv6 tiny Cyrillic ONNX](https://huggingface.co/metrika-labs/PP-OCRv6_tiny_rec_cyrillic_onnx) | Third-party conversion/model card; verify provenance, quality, and license. |
| OCR runtime | [RapidOCR](https://github.com/RapidAI/RapidOCR) | ONNX-oriented CPU inference; benchmark full receipt quality. |
| Small multilingual LLM | [Qwen3-0.6B GGUF](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF) | Test Ukrainian explanations, JSON reliability, and category accuracy. |
| Small multilingual LLM | [Qwen3-1.7B GGUF](https://huggingface.co/Qwen/Qwen3-1.7B-GGUF) | Quantized weights are not total runtime memory; benchmark realistic context. |
| Receipt VLM experiment | [Receipt-VLM Qwen2.5-VL-3B GGUF](https://huggingface.co/mazenDDr/receipt-vlm-qwen2.5-vl-3b-GGUF) | Experimental; Ukrainian readiness and vision-projector memory are concerns. |

AirLLM is an experiment, not the assumed solution to a 4 GB system-RAM limit. Layer-wise loading aimed at constrained GPU VRAM does not guarantee practical CPU-only inference within 4 GB of system RAM.

Compare candidates against llama.cpp GGUF CPU inference and compact ONNX OCR. Measure peak system RAM, CPU utilization, disk traffic, latency, Ukrainian-language quality, structured-output reliability, license, and accuracy on a representative local receipt set. Model weights do not belong in Git; document reproducible download sources and checksums separately.

Prefer OCR plus deterministic parsing for routine receipts. A vision-language model is an optional fallback, not the default for every image.

## Categorization and LLM boundary

Deterministic rules run first: merchant aliases, MCC/category hints, descriptions, known recipients, item names, and learned corrections.

A local LLM may interpret ambiguous descriptions and explanations and suggest categories/items. It must:
- Use only the canonical configured taxonomy.
- Return schema-validated structured suggestions.
- Never invent transaction amounts, receipt lines, or evidence.
- Never execute SQL, code, tools, or financial actions.
- Never directly mutate finalized ledger data.
- Provide confidence/provenance sufficient for deterministic validation or user clarification.

Processing boundary:

`untrusted input → structured suggestion → schema and domain validation → deterministic application or user confirmation`

The model is an assistant to classification, not an authority over the ledger.

A user correction has higher authority than an automated suggestion. Rule precedence and conflict handling must be deterministic, explainable, and tested. A learned rule must record its scope (merchant, item, recipient, account, member, or other context), provenance, confidence, and optional expiry/review status; do not generalize a one-off answer globally without evidence.

The model is an assistant to classification, not an authority over the ledger.

## Evaluation

Maintain a representative, de-identified receipt and transaction test set, including Ukrainian product names, local receipt layouts, discounts, refunds, split purchases, and poor-quality photos.

Measure:
- OCR character/field accuracy.
- Merchant/date/total extraction.
- Item and quantity extraction.
- Arithmetic consistency.
- Transaction/receipt match precision and recall.
- Category accuracy and unnecessary clarification rate.
- Peak RAM, CPU time, latency, and recovery after interruption.

Keep deterministic rule tests independent of LLM execution.
