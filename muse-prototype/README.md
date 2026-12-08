# R&R Finest Auto Glass — Muse-as-the-App Prototype

**What this is:** a complete auto-glass intake → quote → signature → invoice → order workflow run by a Muse agent (no custom server). This README is the instantiation spec: a fresh Muse, given this document plus the workspace files it names, can set up and operate the workflow. It captures the prototype as proven live on Dec 3–4, 2026 (case RR-004, a 2015 Jeep Wrangler windshield, run end to end).

**Owner:** R&R Finest Auto Glass (Lou Pedro, owner; Nelly Sugu, apprentice/builder).
**Status:** prototype. Testing mailbox `rrsdevtesting@gmail.com`; production mailbox `rrsfinest1@gmail.com` (switch on the owner's word — account only, flow unchanged).

---

## 1. Architecture in one paragraph

Customers ask for a quote through a static web page (or by emailing the template directly). The request arrives by **email only** in a strict template. A scheduled listener in the operating Muse account polls the intake mailbox, parses the request into a case, sources the part on MyGrant (cache first), prices it by the shop's fixed rule, renders a quote PDF, and **waits for a human to approve** before anything is sent. The customer's typed-name email reply is their signature; the invoice is then generated from the signed quote exactly and emailed automatically. Ordering the part on MyGrant, notifying the customer, and dispatching the technician follow. All state lives in plain files in the prototype workspace (§4). The web page has no intelligence — it only composes the email.

## 2. What a new Muse instance needs (prerequisites)

1. **This README** and the workspace files in §4 (create them from the formats given if absent).
2. **Connected Gmail** for the intake mailbox and the shop mailbox, with send/read permission.
3. **A browser login for mygrantglass.com** (the shop's account) saved in the secure vault — used for part lookups and ordering. Never invent a price; never present test/mock data as real.
4. **Two scheduled jobs** (§7) recreated in the operating account: the intake listener and the quote-approval watcher.
5. **A PDF renderer** for quote/invoice PDFs (the reference setup uses WeasyPrint via a Python venv; any HTML→PDF renderer that preserves the layouts is acceptable).
6. **An approvals surface** — either a dedicated chat in the operating Muse ("R&R Intake — Quote Approvals") or an approval email thread in the shop inbox (§8). One of the two must exist before the first case is processed.

## 3. The customer front door — Get Quote page

A single self-contained HTML page (`get-quote.html`, hosted on the shop's GitHub Pages site, linked from the homepage's single "Get Quote" button):

- **Step 1 — Vehicle.** Default path is a **VIN door-jamb reader**: the page uses the device camera (live barcode scan where supported, or a photo of the sticker read on-device via OCR) to capture the 17-character VIN — no photo is uploaded or kept. The VIN is validated (length, charset, check digit) and **decoded live via the free NHTSA vPIC API**; the decoded vehicle is shown as a confirmation card. Fallbacks: type the VIN (same validation + decode), or "Other vehicle" → Year/Make/Model dropdowns (models loaded from vPIC).
- **Step 2 — Glass.** Illustrated card picker: Windshield / Back Glass / Sunroof-Moonroof / Driver Side / Passenger Side / Other. Side picks expand to Front door / Rear door / Quarter glass.
- **Send screen (no step 3).** Summary + one big **"Email my request"** button (a `mailto:` that opens the customer's own default mail app), with Gmail / Outlook / Yahoo web-compose links behind a "Use a different email app" toggle. Every option opens a compose prefilled with To = the active intake mailbox (a single `SHOP_INBOX` constant at the top of the page script), Subject = `GLASS QUOTE REQUEST — <glass> — <vehicle>`, Body = the template in §5. One optional name field prefills the `Name:` line; otherwise the sender's From name is used. We reply to the address the customer sends from — no contact form needed.

## 4. State files (the system of record)

All in the prototype workspace. Plain Markdown — the agent reads and writes them directly.

| File | Holds |
|---|---|
| `CASES.md` | The case ledger. One block per case (RR-001, RR-002, …): customer, vehicle, VIN, glass, sourcing (staff-only part/cost), pricing lines, status, every Gmail message ID touched, signature record, invoice number, order receipt. Next-case counter at the top. |
| `VIN_CACHE.md` | Parts cache keyed by VIN: decoded descriptor, glass type, part (staff-only), WFS molding, price at lookup, date, case. **Checked before any lookup; every fresh lookup is written back the same run.** |
| `quotes/` | Quote PDFs (`RR-###-QUOTE-Q#.pdf`) and signed-quote records (`…-SIGNED.md`). |
| `invoices/` | Invoice PDFs (`RR-###-INV#.pdf`) + their HTML sources. |
| `cases/<case-id>/` | Per-case working files (photos, email bodies). |
| `EMAIL_INTAKE.md` | The email-intake spec this README summarizes (§§5–6). |
| `README.md` | The running rulebook (all standing rules with dates). |

## 5. The intake template (the only trigger)

An email counts as intake **only** if the subject starts with `GLASS QUOTE REQUEST` (case-insensitive) **and** the body carries these labeled lines:

```
VIN: <17-char VIN, or NOT PROVIDED>
Glass needed: <windshield / back glass / front driver door / front passenger door / rear driver door / rear passenger door / quarter glass / sunroof / other>
Name: <customer name>
Insurance claim: <No / Yes — claim filed / Yes — claim not filed yet>
Insurer / claim # (optional):
Phone (optional):
Service location (optional):
Notes (optional): <year/make/model when no VIN>
```

Non-template mail is never auto-processed. Dedupe by Gmail message ID — a message is never processed twice.

## 6. The pipeline (per case)

1. **Detect** — listener finds a new template email (§7).
2. **Parse** — extract fields. Decode any VIN via NHTSA vPIC and validate the check digit.
3. **VIN-flag rule (unified)** — no VIN, or VIN invalid/undecodable:
   - Glass that does **not** need a VIN lookup (anything but windshield/back glass) → flag the case to the human, but still source via free Year/Make/Model and quote, flag attached.
   - Windshield / back glass → flagged, **never priced, never guessed**; waits for a human to resolve the VIN.
4. **Open case** — next RR number in `CASES.md`.
5. **Cache check** — VIN + glass type in `VIN_CACHE.md`? Hit → reuse the part, no lookup, and note "part from cache (looked up <date>)" when surfacing.
6. **Source (MyGrant, browser, shop account)** —
   - Default: **free Year/Make/Model search**.
   - Windshield / back glass: **paid VIN lookup ($1), pre-approved by policy**, when a VIN is available.
   - **NO-MOPAR RULE: never source, price, or order the Mopar (MOP) variant** — it is the most expensive version of the same glass. When the branded variant's listing names a standard equivalent (e.g. "Non-Logo Part = DW01668"), take that part.
   - **WFS rule:** if a part's page shows a WFS number, that part is the job's **molding** — capture it, list it, price it into the parts base, order it with the main part.
   - Write the result to the cache the same run. Ambiguous variants or no candidate → surface what was found; never invent a part or price.
6b. **Insurance branch (decided 2026-12-08, from the owner's own GEICO claim, referral 362399).** The send screen asks every customer: *"Is this an insurance claim, and have you already put in the claim?"* If **filed**: the channel is Insurance — **no MyGrant lookup, no Direct pricing**. The insurer's TPA (e.g. GEICO → Safelite Solutions) verifies the damage itself (photo of the glass, a coin at the crack, the corner glass-ID etch) and emails the shop a **work order PDF naming the exact NAGS part**. Check the shop inbox for a referral matching the customer + vehicle: found → record referral #, part, insurer, deductible, and terms on the case; that part is the part to order, and billing follows the work order (glass at NAGS list −52%, labor $40/hr, customer owes the deductible); surface through the email gate with the work-order summary (no Direct quote PDF). Not found → the case waits as `AWAITING SAFELITE WORK ORDER` and the listener re-checks each run — never fall back to Direct sourcing. If **not filed yet**: flag to staff and hold; the customer files first and names the shop as preferred. If **no**: Direct pipeline as below.
7. **Price (Direct channel only** — insurance handled by step 6b; auction requests escalate to staff):
   `Total = (parts cost + $125) + $125 labor + 6.25% × (parts cost + $125)`
   Profit ex-tax is exactly **$250, including the $125 labor**. Tax is on the marked-up parts only — **never on labor**.
8. **Quote PDF** — customer-facing lines only: a glass line in plain words carrying the vehicle's pertinent decoded details (year/make/model + e.g. Electric, SUV, AWD, doors, origin), labor, tax (labeled as on glass/parts only), total. **Never on customer documents: part number, the VIN itself, supplier name, supplier cost, or profit.** Valid **5 days**.
9. **HUMAN GATE** — the prepared quote (summary + PDF) surfaces on the approvals surface (§8). **Nothing is sent before a staff approval.**
10. **Send on approval** — quote PDF emailed as a **reply in the customer's own intake thread** from the active mailbox. Body states the total, the validity date, and the instruction: *reply with your typed full name — that reply is your signature.*
11. **Signature → invoice (automatic, no approval needed)** — a reply with the customer's typed full name (first + last) is the signature. Record it (`quotes/…-SIGNED.md` + ledger), generate the invoice **from the signed quote exactly** (same lines, same total), and email the **invoice PDF as a reply in the same thread**. Invoices are always PDF attachments in the thread — never links.
12. **Order (proven live once; treat as a staff-directed phase)** — order the sourced part(s) on MyGrant under the case's PO (the RR number). **Fulfillment is ALWAYS pickup / will-call at the branch — the technician collects it himself. Never freight/delivery.** Review the cart before checkout; the total must match the sourced price. Then: client email ("your glass has been ordered", confirmation number, service location) and a tech dispatch email (job card: customer, vehicle, VIN, part, receipt, car location, invoice total).

## 7. Scheduled jobs (recreate in the operating account)

- **Intake listener — every 15 minutes.** Poll the active intake mailbox for new template emails (§5 trigger); run the pipeline through step 9 (surface + wait). 15 minutes (not faster) to stay clear of Gmail rate limits. Email-intake cases are owned end-to-end by this flow.
- **Quote-approval watcher — every 5 minutes.** For cases opened *outside* email intake (e.g. intake taken in chat) with status QUOTE SENT / awaiting signature: check the shop mailbox for the customer's reply in the quote thread; a typed-name approval = signature → record it, generate the invoice, email it as a reply (step 11), report. It must skip cases marked `INTAKE (email)`. **Neither job ever sends reminder emails and neither orders parts on its own.**

## 8. The human gate — two interchangeable surfaces

The gate is a *function*, not a place: **a prepared quote waits; a named staff member approves; only then is it sent.**

- **Chat surface (current):** the quote is posted in a dedicated approvals chat in the operating Muse account; staff reply "approve" (with the case number when several are open).
- **Email surface (ACTIVE since 2026-12-08):** the agent emails the prepared quote (summary + PDF attached) from the intake mailbox to the shop inbox with the subject `APPROVAL NEEDED — <case> — <total>`; a staff reply in that thread containing "APPROVED" is the approval, and the listener acts on it on its next run. Works with any Muse brain — the staff never need to open Muse. The chat surface remains as the FYI/reporting surface.
- Either way the approval, approver, and time are recorded in the case ledger.

## 9. Hard rules (each one bought by a real mistake — do not relax)

1. **PRE-SEND FIGURE CHECK.** Before any quote/invoice email is reported as sent: compose dollar amounts **without passing them through a shell** (write the body to a file or use a non-shell call — a `$441.09` inside a double-quoted shell string is eaten by variable expansion and goes out as `41.09`), then **read the sent message back and diff every figure against the attached PDF**. Any mismatch → correction reply in the same thread immediately.
2. **REPLY TO THE CUSTOMER'S MESSAGE.** A Gmail reply must target a message **from the customer**. Replying to the shop's own sent message produces a self-addressed email that sits in the shop's inbox and never reaches the customer. After sending, **verify delivery in the recipient's mailbox**, not just in Sent.
3. **NO-MOPAR** (§6.6) and **PICKUP ONLY** (§6.12) and **WFS = molding** (§6.6).
4. **No guessing.** Missing/ambiguous data is surfaced to the human, never filled in. Never invent a part, price, or vehicle detail.
5. **Customer documents never leak** part numbers, VINs, supplier names, costs, or profit (§6.8).
6. **Signature before invoice, always.** The invoice is generated from the exact signed quote version — same lines, same total. No invoice without a signed quote.
7. **Direct channel only.** Insurance/auction work has different economics and is escalated to staff, never auto-quoted.

## 10. Email bodies (reference wording)

- **Quote send:** greeting; "Your quote from R&R Finest Auto Glass is attached (Quote <id>)."; vehicle line; "Total: $<total> (glass $<g> + labor $125.00 + tax $<t> — tax is 6.25% on glass/parts only; labor is not taxed)"; "Valid for 5 days, through <date>."; "To approve this quote, reply to this email with your typed full name — that reply is your signature. Your invoice will be generated from the signed quote at exactly this total and emailed to you."
- **Invoice send:** "Your invoice from R&R Finest Auto Glass is attached (Invoice <id>), generated from your signed Quote <id>." + vehicle + "Total due: $<total> (…same breakdown…)" + next step.
- **Order confirmation (client):** glass ordered + supplier confirmation number + pickup by our technician + service location + "we will reach out to confirm timing."
- **Tech dispatch:** full job card (§6.12).

## 11. Worked example — RR-004 (the proof run, Dec 3–4, 2026)

Intake in chat (photos + text) → VIN `1C4BJWDG9FL691021` read from the door-jamb photo → decoded: 2015 Jeep Wrangler Sport → cache miss → paid MyGrant VIN lookup → DW01881 GTN MOP $172.50 ⚠ (Mopar — the error that created rule §9.3; correct part DW01668 GTN FYG, $58.50) → priced $172.50 + $125 + $125 + $18.59 = **$441.09** → quote PDF emailed (body figures garbled ⚠ — created rule §9.1; first correction self-addressed ⚠ — created rule §9.2) → signed by typed-name reply → Invoice RR-004-INV1 ($441.09) emailed, figure check passed → MyGrant order **S76564015**, $172.50, PO RR-004 (went out as freight ⚠ — created the pickup rule) → client + tech emails → **Lou picked the glass up at the Randolph branch and replaced the windshield at Copeland Toyota, Brockton. Job complete.**

## 12. Known limits of the prototype

- Runs inside one Muse account: the operating account's connections, vault logins, and scheduled jobs are the runtime. It is not multi-tenant software (the production path is the companion app, Case Core, in the same repo).
- Gmail rate limits are real: keep listener cadence at 15 minutes and batch reads.
- The page's VIN reader (camera barcode/OCR) and mail-app handoffs only truly run on the customer's device — test on a real phone before calling the page done.
- MyGrant has no online order modification: a fulfillment mistake is fixed by calling the branch, or not at all — hence the cart review before checkout.
