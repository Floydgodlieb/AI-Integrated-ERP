# System Blueprint — AI-Integrated ERP

Version 1.1 · 30 November 2026 · Companion to [PRD](PRD.md)

Status — Draft for team and supervisor review. Updated following the team’s decision to build its own program. This is the target architecture for the replacement program. The framework, database engine, model provider and implementation status require verification against the new code. Earlier repository components provide reference implementations.

## Business workflow

An operator describes a sale. The AI extracts its intent, customer name, product names and quantities. The backend validates the request and resolves those names against the program’s stored records. Missing or ambiguous details return to the operator for clarification. The backend obtains prices, prepares the review and highlights possible duplicates. The operator approves or rejects. Approval creates an application draft and records the outcome. Later posting or sales confirmation follows the organisation's authorised application workflow.

Example input is “Create a sales order for Pepsi with 3 Chair.” With the seeded Chair price of 50.00, review shows three chairs and a 150.00 subtotal before tax. Rejecting leaves the ERP unchanged. Approving creates a draft quotation with a returned ID.

## Architecture and component status

```mermaid
flowchart TD
  U[Operator] --> UI[Program chat and approval interface]
  UI --> API[Application backend]
  API --> AI[AI intent extraction]
  AI --> V[Validation and entity resolution]
  V --> SERVICE[Order and invoice service]
  SERVICE --> DB[(Program database)]
  V --> REVIEW[Catalogue pricing and duplicate review]
  REVIEW --> UI
  API --> AUDIT[Durable request and audit records]
  SERVICE --> ATTR[Campaign and channel attribution]
  ATTR --> REPORT[Marketing report or export]
  EXT[External AI assistant] -. planned .-> MCP[MCP adapter]
  MCP -. shared workflow .-> V
```

| Component | Responsibility | Implementation check |
| --- | --- | --- |
| Interface | Chat, clarification, pricing review and approval | Confirm framework and interface behaviour |
| Backend | Validation, permissions and independent sessions | Verify authentication and approval ownership |
| AI | Extract customer, products, quantities and optional campaign/channel | Confirm provider and measure extraction accuracy |
| Resolver | Resolve application record names and ask on ambiguity | Evaluate matching method and thresholds |
| Transaction service | Create drafts using trusted catalogue prices | Verify atomic writes, retries and returned IDs |
| Persistence | Business records and durable request-to-record audit links | Confirm database, schema and restart behaviour |
| Marketing extension | Save campaign/channel attribution and report confirmed orders | Proposed extension requiring agreement and testing |
| MCP | External assistant access to the shared workflow | Confirm owner and implementation |

## Request states and approval boundaries

```mermaid
stateDiagram-v2
  [*] --> Received
  Received --> Validating
  Validating --> NeedsClarification: missing or ambiguous details
  NeedsClarification --> Validating: operator selects or corrects
  Validating --> Rejected: invalid or unsupported action
  Validating --> AwaitingApproval: details and review ready
  AwaitingApproval --> Cancelled: operator rejects
  AwaitingApproval --> Expired: timeout or disconnected client
  AwaitingApproval --> CreatingDraft: operator approves
  CreatingDraft --> DraftCreated: the program returns record ID
  CreatingDraft --> Failed: the program reports failure
```

The intended approval workflow permits draft creation. It does not post an invoice or confirm a sales order. Clarification selection resolves a name and leads to the review step. It is separate from approval to create.

The proposed shared service must accept each approval once, verify the owning operator and expiry, and preserve an accurate outcome on retries. A network timeout during creation can leave the result uncertain. Reconcile with the transaction database before offering a retry that could duplicate the record. Duplicate warnings alone do not provide idempotency.

## Data model and ownership

| Entity | Main data | System of record |
| --- | --- | --- |
| Customer | ID, name, contact attributes | Program customer table |
| Product | ID, name, SKU/reference, price | Program catalogue and pricing configuration |
| Order | Customer, lines, quantities, saved prices, amounts and state | Program order and order-line tables |
| Invoice | Customer, lines, amounts and state | Program invoice and invoice-line tables |
| Campaign/channel | ID, name and active status | Program campaign/channel tables |
| Attribution | Order ID, optional campaign/channel IDs, original source text | Program attribution fields or linked table |
| Request | Request ID, original text, action, operator, timestamps and status | Durable workflow/audit storage |
| Resolution | Request ID, supplied name, selected record ID, method, score and review decision | Durable workflow/audit storage |
| Approval/outcome | Request ID, decision, operator, expiry, created record ID or error | Durable workflow/audit storage |

These are proposed logical entities. Match the physical table and field names to the program’s actual schema.

Use the request ID to join the input, resolution, approval and created-record outcome. A stable reference stored on the draft, or an equivalent durable mapping, must make this link inspectable. Define retention and access before using real personal data.

The earlier prototype used JSONL events and in-memory conversations. The full durable mapping, authenticated operator and recovery semantics require verification.

## Interface contract and MCP proposal

The backend should receive business intent containing an action, customer name, product names and positive quantities. Record IDs, prices, tax rules and record state come from trusted application services and stored configuration. Validate supported actions and reject unexpected fields. The earlier data-contract document is a proposal and contains choices that differ from later decisions, especially price overrides. The replacement program obtains prices from its catalogue or configured price list.

Proposed MCP tools are `lookup_records`, `prepare_sales_order`, `prepare_customer_invoice`, `approve_draft` and `reject_draft`. Preparation returns either clarification information or a pending action ID with review details. Approval returns a draft ID only after the authorised decision. Tool names and transport are proposals for review. Reuse the same validation, resolution, approval and persistence service for MCP and the chat API.

The earlier prototype chat uses server-sent events such as `confirmation_required`, `tool_call`, `token` and `done`. Choose the interface transport for our program and reuse the same business service across clients. Document MCP tool schemas and demonstrate the flow from an external assistant.

## Price and matching behaviour

The program should compute subtotals from catalogue product list prices. Saved application amounts can also depend on customer price lists, currency, units, taxes and configuration. Verify review-to-saved-price equality for the supported setup and define its limits. Custom price lists require dedicated tests before broader claims.

The earlier prototype matching was deterministic exact-first matching with partial fallback, basic plural handling and user selection when ambiguous. Optional unknown-product suggestions are constrained to real catalogue names and require selection. Numeric confidence and threshold evaluation are planned charter work. Compare an exact/partial baseline with an appropriate alternative on the same held-out synthetic cases.

## Verification and delivery sequence

1. Team reviews scope, business rules, contract and MCP ownership with Witek.
2. Freeze a reproducible synthetic dataset and label the 30-to-50-prompt evaluation set.
3. Complete durable traceability and approval ownership/retry checks.
4. Implement the MCP adapter over the shared service and test with an external assistant.
5. Measure entity precision/recall, threshold behaviour, complete sales-order accuracy and entry time.
6. Repeat approval, rejection, ambiguity, pricing and two-session checks on the final commit. Save versioned evidence and rehearse the demonstration.

The 16 November browser test used the earlier Odoo prototype at `f6bb128`. Repeat approval, rejection, ambiguity, pricing and simultaneous-session checks against the replacement program, recording its code commit, data version and saved records.

## Marketing workflow in our program

An operator may add “from our Instagram Spring Office campaign” to a sales request. Extraction captures the supplied campaign/channel. The backend resolves those names against the program’s agreed lists and asks about unclear matches. Review displays the source alongside order details. Approval saves the order and its attribution together.

A report or export groups confirmed orders by campaign/channel, showing order count, order value before tax and missing-source share for an agreed period and currency. Display drafts separately. Attribution is operator-reported. Campaign spend and exposure/lead data are needed for ROI, ROAS and conversion rates.

Test explicit, omitted and ambiguous sources, corrections, rejection, saved attribution and report totals. This extension remains proposed for team approval.

## Questions for the meeting

- Does this architecture/workflow document match Witek's intended blueprint format?
- Which assistant and MCP transport will be used for the acceptance demonstration, and who owns the adapter?
- Which matching method and confidence threshold will be evaluated?
- Will the demonstration use only seeded list prices or customer-specific price lists?
- How will original input, authenticated approval and the created application record remain linked after restart?
- What evaluation set and measurement procedure will establish the charter's greater-than-90% sales-order result?

## Sources

- Project charter supplied to the team and stakeholder notes supplied on 23 November.
- [Recorded decisions](../decisions/DECISIONS.md)
- [Earlier prototype resolver](../../../Application/V3.1/backend/resolver.py)
- [Earlier prototype intent schema](../../../Application/V3.1/backend/intent_schema.py)
- [Data-contract proposal](data-contract/DATA-CONTRACT.md)
- [Recorded tests](../tests/TEST-RESULTS.md)
