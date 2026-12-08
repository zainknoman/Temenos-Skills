# DE Workflow: Configuration, Firing, and Carrier Stages

## 1. T24 DE Configuration Sequence

For one new document type on a **custom (interface) carrier**, configure:

```
DE.MESSAGE <MsgType>                      variables of the message
  → DE.MAPPING <MsgType>.<App>.1          HANDOFF positions → variables (map 5.n → CUSTOMER!)
  → DE.FORMAT.XML <MsgType>.1.1.<LANG>    one per language (e.g. GB, AR)
  → DE.PRODUCT <Company>.<MsgType>.ALL    CARRIER.ADDR.NO = <CARRIER>.1, LANGUAGE, FORMAT 1
  → <PKG>.DE.EVENT.MAPPING <txn code>     txn code → DE.MAPPING key + categories + doc code
  → VERSION / VERSION.CONTROL             handoff routine attached as auth routine (see §3a)
```

Shared once per carrier (not per document):

```
DE.CARRIER <CARRIER>        ADDRESS = PRINT, FORMAT.MODULE = XML, CARRIER.MODULE = GENERIC,
                            INTERFACE = <IF>
DE.INTERFACE <IF>           OUT.IF.ROUTINE = <PKG>.DE.PRINT.INTERFACE
EB.API <PKG>.DE.PRINT.INTERFACE / <PKG>.<CLIENT>.CLIENT (Java, see §12)
BATCH + TSA.SERVICE BNK/<CARRIER>.OUT, TSA.WORKLOAD.PROFILE   (see §10)
<PKG>.GATEWAY.PARAM <CARRIER>  credentials + URLs
```

Notes:
- The carrier is **not** chosen on DE.ADDRESS. DE.PRODUCT `CARRIER.ADDR.NO` (`<CARRIER>.1`) selects
  the DE.CARRIER record; the carrier's ADDRESS type (`PRINT`) means the customer's auto-created
  `PRINT.1` DE.ADDRESS is used, so no new DE.ADDRESS record is needed for normal customers.
- Format records are `DE.FORMAT.XML` because the carrier's FORMAT.MODULE is `XML`;
  `DE.FORMAT.PRINT` is only for physical-printer carriers.
- DE.MESSAGE.GROUP / DE.CUSTOMER.PREFERENCES are optional - see §11.

---

## 2. `<PKG>.DE.EVENT.MAPPING` Table

This is the project-specific bridge between a T24 transaction type code and one or more `DE.MAPPING` keys.

**Record ID** = the transaction type code (e.g., `FT.OWN.ACC` for FT).

### Field Layout (from `<PKG>.DE.EVENT.MAPPING.FIELDS`)

```
@ID             — transaction type code
LL.DESCRIPTION  — free text description
DR.DE.MAPPING   — multi-value: DE.MAPPING key(s) for DR side
  DR.CATEGORY   — sub-value per DR.DE.MAPPING: account category filter
  DR.DOC.CODE   — sub-value: document code sent to Docupilot
  DR.USER.REF   — sub-value: user reference
  DR.PARAM.CODE — sub-value: parameter code sent to Docupilot
CR.DE.MAPPING   — multi-value: DE.MAPPING key(s) for CR side
  CR.CATEGORY   — sub-value per CR.DE.MAPPING: account category filter
  CR.DOC.CODE   — sub-value: document code
  CR.USER.REF   — sub-value: user reference
  CR.PARAM.CODE — sub-value: parameter code
LOCAL.REF       — local reference (optional)
```

**Field notation in FIELDS routine:**
- `XX<FIELDNAME` — multi-value (linked to previous `<` field)
- `XX-XX.SUBFIELD` — sub-value (child of multi-value above)
- `XX>FIELDNAME` — sub-multi-value

### Category Filter Logic

In the handoff routine, only fire DE if the account's category matches the configured filter:
```jBC
IF INDEX(DrCategory, debitAccountCategory, 1) THEN
    ;* populate Array.5 and call ApplicationHandoff
END
```
`DrCategory` holds the categories for that mapping (one per sub-value).

> **Category matching:** `INDEX(categoryList, accountCategory, 1)` is a *substring* test - category
> `1001` also matches inside `10001`, and a blank list never matches. Prefer the exact test below
> (the field is sub-valued, one category per sub-value; blank = all categories):
>
> ```jBC
> categoryOk = @FALSE
> IF DrCategory EQ '' THEN
>     categoryOk = @TRUE
> END ELSE
>     LOCATE debitAccountCategory IN DrCategory<1,1,1> SETTING catPos THEN categoryOk = @TRUE
> END
> IF categoryOk THEN ...
> ```
>
> Till (cash) internal accounts carry category **10001** - include it on the till side of TELLER
> mappings or no DE.O.HEADER is created.

---

## 3. DE Firing Flow (Outward)

```
T24 transaction AUTHORISE
        ↓
Version routine / AA Activity Hook calls handoff routine
<PKG>.DE.FT.DETAILS / <PKG>.DE.TT.DETAILS / <PKG>.DE.AA.DETAILS
        ↓
Read <PKG>.DE.EVENT.MAPPING by transaction type
        ↓
For each DR/CR mapping key:
  - Filter by account category
  - Populate Array.5
  - DE.API.ApplicationHandoff(Rec1..Rec9, MapKey, VKey, ErrorMsg)
        ↓
VKey = DE message reference (stored in DeliveryOutref)
        ↓
DE.O.HEADER created (UNFORMATTED); ID queued on F.<CARRIER>.OUT.LIST
        ↓
Service BNK/<CARRIER>.OUT (DE.OUTWARD) formats with DE.FORMAT.XML and calls
DE.INTERFACE OUT.IF.ROUTINE = <PKG>.DE.PRINT.INTERFACE (the carrier)
        ↓
<PKG>.DE.PRINT.INTERFACE:
  1. Read <PKG>.GATEWAY.PARAM 'DOCUPILOT' for credentials
  2. Extract documentCode, userReference, parameterCode from deliveryPackage
  3. Extract TRANS.REF (=DE message ID) from deliveryPackage
  4. Build JSON payload
  5. Call <PKG>.DE.DOCU.PROCESS.API → CALLJ to Java Docupilot client
  6. Log request/response
  7. Write audit to <PKG>.DE.DOCU.RESPONSE
```

---

## 3a. Wiring the Handoff Routine (TELLER and other VERSION-driven apps)

The handoff routine runs as a **VERSION.CONTROL authorisation routine**:
- `VERSION.CONTROL TELLER` (all TELLER versions) or `VERSION.CONTROL TELLER,<VERSION>` (one version):
  `AUTH.RTN` = `<PKG>.DE.TT.DETAILS` (EB.API record must exist).
- The VERSION.CONTROL routines only run for a VERSION whose **`EXC.INC.RTN = YES`**. A version with
  `EXC.INC.RTN` blank/NO silently skips them — the most common reason for "DE never fires".

**DE not firing — checklist**
1. The transaction went through a VERSION with `EXC.INC.RTN = YES`, and was **authorised**.
2. VERSION.CONTROL holds the handoff as auth routine; the routine is compiled and has an EB.API record.
3. `<PKG>.DE.EVENT.MAPPING` has a record for the txn code (`TeTransactionCode` / `TransactionType`).
4. The account category of that side is in the mapping's category list (till cash = `10001`).
5. The DE.MAPPING key in the event mapping exists (`<MsgType>.<App>.1`).
6. Then look at `DE.O.HEADER` (via the record's delivery reference or the handoff log).

**Shared transaction codes.** The event mapping is keyed by transaction code, so two documents that
use the same TELLER code (e.g. two versions posting the same code) cannot both be produced. Options:
1. Key by version with fallback (small code change, codes stay shared):
   ```jBC
   versionName = EB.SystemTables.getPgmVersion()          ;* ',MY.VERSION'
   mappingRecord = <PKG>.LocalDevelopments.<Pkg>DeEventMapping.Read(txnCode:versionName, mapErr)
   IF mappingRecord EQ '' THEN
       mappingRecord = <PKG>.LocalDevelopments.<Pkg>DeEventMapping.Read(txnCode, mapErr)
   END
   ```
   (check the @ID length/type in the FIELDS routine allows `<code>,<VERSION>`).
2. Split by account category if the two documents differ by account type.
3. Create separate transaction codes (cleanest reporting; needs TELLER.TRANSACTION setup).

---

## 4. Delivery Package Fields

When `<PKG>.DE.PRINT.INTERFACE` is called by the DE framework, `deliveryPackage` is a field-mark-delimited string. Keys are located with `FINDSTR`:

```jBC
FINDSTR 'documentCode'  IN deliveryPackage SETTING pos THEN documentCode  = deliveryPackage<pos+1>
FINDSTR 'userReference' IN deliveryPackage SETTING pos THEN userReference = deliveryPackage<pos+1>
FINDSTR 'parameterCode' IN deliveryPackage SETTING pos THEN parameterCode = deliveryPackage<pos+1>
FINDSTR 'TRANS.REF'     IN deliveryPackage SETTING pos THEN transactionId = deliveryPackage<pos+1>
```

`genericData` (parameter 3) carries the full DE message ID in `FIELD(genericData,@FM,1)`.

---

## 5. Docupilot JSON Payload Format

```json
{
  "documentCode": "<doc code>",
  "userReferenceId": "<user ref>",
  "parameters": [
    { "code": "<param code>", "value": "<transaction id>" }
  ]
}
```

Full payload sent to Java: `username|password|tokenUrl|endpointUrl|{json}` (pipe-delimited).

---

## 6. EB.API Configuration for Java Bridge

The Java class is configured in `EB.API` table, record `<PKG>.DOCUPILOT.CLIENT`:

| Field | Meaning |
|-------|---------|
| `EB.SystemTables.Api.ApiJavaClass` | Java class name |
| `EB.SystemTables.Api.ApiJavaMethod` | Java method to invoke |
| `EB.SystemTables.Api.ApiJavaPackage` | Java package name |

Called via:
```jBC
CALLJ fullClassName, methodName, fullPayload SETTING theResponse ON ERROR
    errorMsg = SYSTEM(0)
END
```

CALLJ error codes: 1=JVM thread, 2=JVM DLL missing, 3=class not found, 4=Unicode error, 5=method not found, 6=constructor missing, 7=instantiation failed.

---

## 7. T24 Classic DE Pipeline (Outward)

Understanding the three lifecycle stages helps troubleshoot DE issues:

### Stage 1 — Mapping (automatic, on authorise)
1. T24 application calls `APPLICATION.HANDOFF` with 9 data arrays + MapKey.
2. Values written to `F.DE.O.HANDOFF` (10-row dimensioned array; row 9 = user-defined; row 10 = reserved).
3. Row 0 positions hardcoded: `0.0=DELIVERY.KEY`, `0.1=MAPPING.KEY`, `0.2=BANK.DATE`.
4. `DE.O.MAP.MESSAGE` maps HANDOFF positions → DE.MESSAGE variables using DE.MAPPING record.
5. `DE.DETERMINE.CARRIER` reads DE.ROUTING → DE.PRODUCT (most specific match) → DE.ADDRESS.
6. `DE.O.HEADER` record created with initial status `UNFORMATTED`.
7. Delivery ID written to activation file: `F.PRINT.OUT.LIST` (print) or `F.SWIFT.OUT.LIST` (SWIFT) or `F.EMAIL.OUT.LIST` / `F.SMS.OUT.LIST` / `F.SECUREMSG.OUT.LIST`.
8. Actual unformatted message written to `F.DE.O.MSG`.
9. Errors → ID written to `F.DE.O.REPAIR`.
10. HOLD → ID written to `F.DE.O.HOLD.KEY`.

**Prerequisite for FT:** `FT.TXN.TYPE.CONDITION` record for the transaction type must have `DR.ADVICE.REQD=Y` and `CR.ADVICE.REQD=Y`.

### Stage 2 — Formatting (user-started services)

| Service | Runs routine | Reads format app |
|---------|-------------|-----------------|
| `BNK/PRINT.OUT` | `DE.OUTWARD` | `DE.FORMAT.PRINT` |
| `BNK/SWIFT.OUT` | `DE.OUTWARD` | `DE.FORMAT.SWIFT` |
| `BNK/EMAIL.OUT` | `DE.OUTWARD` | `DE.FORMAT.XML` |
| `BNK/SMS.OUT` | `DE.OUTWARD` | `DE.FORMAT.XML` |
| `BNK/SECUREMSG.OUT` | `DE.OUTWARD` | `DE.FORMAT.XML` |
| `BNK/<CARRIER>.OUT` | `DE.OUTWARD` | `DE.FORMAT.XML` (custom GENERIC carrier — see §10) |

`DE.OUTWARD` flow: read `DE.CARRIER` → determine FORMAT.MODULE → read format record → format advice → write to formatted queue → update DE.O.HEADER to `FORMATTED`.

**Formatted queues:**
| Queue | Contents |
|-------|---------|
| `F.DE.O.PRI.FORMS` | PRINT formatted IDs |
| `F.DE.O.MSG.<FORM.TYPE>` | PRINT formatted messages |
| `F.DE.O.PRI.SWIFT` | SWIFT formatted IDs (no interface) |
| `F.DE.O.MSG.SWIFT` | SWIFT formatted messages (no interface) |
| `F.DE.O.MSG.<INTERFACE>` | Messages for a custom interface |
| `F.DE.O.PRI.EMAIL` | EMAIL formatted IDs |
| `F.DE.O.MSG.EMAIL` | EMAIL formatted messages |
| `F.DE.O.PRI.SMS` | SMS formatted IDs |
| `F.DE.O.MSG.SMS` | SMS formatted messages |
| `F.DE.O.PRI.SECUREMSG` | SECUREMSG formatted IDs |
| `F.DE.O.MSG.SECUREMSG` | SECUREMSG formatted messages |

### Stage 3 — Carrier Control

- **PRINT**: start `XXX/DE.PRINT` → sends to physical printer; on success `MSG.DISPOSITION=ACK`; messages removed from formatted queue
- **SWIFT (no interface)**: start `XXX/SWIFT.OUT`
- **SWIFT (with interface)**: `DE.OUTWARD` invokes the interface routine directly; no extra service needed
- **EMAIL**: `DE.EMAIL.JAVA.INTERFACE` → `EB.API` record `DE.EMAIL.CLIENT` → Java → SMTP server
- **SMS**: `DE.SMS.JAVA.INTERFACE` → `EB.API` record `DE.SMS.CLIENT` → Clickatell SMS gateway
- **SECUREMSG**: `SECURE.MSG.INTERFACE` → OFS string → `F.OFS.MESSAGE.QUEUE` → service `BNK/OFS.MESSAGE.SERVICE` → creates `EB.SECURE.MESSAGE` record

All sent messages stored in `F.DE.SENT.<CARRIER>`; history in `F.DE.O.HISTORY`.

---

## 7a. Complete Queue File Reference

| File | Purpose | Stage |
|------|---------|-------|
| `F.DE.O.HANDOFF` | Raw data arrays from APPLICATION.HANDOFF | Mapping |
| `F.PRINT.OUT.LIST` | Unformatted PRINT advice IDs | Mapping |
| `F.SWIFT.OUT.LIST` | Unformatted SWIFT advice IDs | Mapping |
| `F.EMAIL.OUT.LIST` | Unformatted EMAIL advice IDs | Mapping |
| `F.SMS.OUT.LIST` | Unformatted SMS advice IDs | Mapping |
| `F.SECUREMSG.OUT.LIST` | Unformatted SECUREMSG advice IDs | Mapping |
| `F.DE.O.MSG` | Actual unformatted messages | Mapping |
| `F.DE.O.REPAIR` | Repair queue (failed mapping or formatting) | All |
| `F.DE.O.HOLD.KEY` | Messages placed on HOLD | Mapping |
| `F.DE.O.PRI.FORMS` | Formatted PRINT IDs | Formatting |
| `F.DE.O.MSG.<FORM.TYPE>` | Formatted PRINT messages | Formatting |
| `F.DE.O.PRI.SWIFT` | Formatted SWIFT IDs | Formatting |
| `F.DE.O.MSG.SWIFT` | Formatted SWIFT messages | Formatting |
| `F.DE.O.MSG.<INTERFACE>` | Formatted messages for interface | Formatting |
| `F.DE.SENT.<CARRIER>` | Successfully sent messages | Carrier |
| `F.DE.O.HISTORY` | All formatted advices ever sent | Carrier |
| `F.CUSTOMER.HOLD` | Messages held for customer (HOLD.OUTPUT=Y) | Carrier |
| `F.SWIFT.IN.LIST` | Inward SWIFT IDs (unformatted) | Inward |
| `F.DE.I.MSG` | Inward unformatted messages | Inward |
| `F.DE.I.MSG.<APP.QUEUE>` | Inward messages for specific application | Inward |
| `F.DE.XML.SCHEMA` | XML schema definitions (XSD) for XML format records | Formatting |
| `F.OFS.MESSAGE.QUEUE` | OFS strings for SECUREMSG processing | Carrier |
| `F.OFS.RESPONSE.QUEUE` | Responses from OFS.MESSAGE.SERVICE | Carrier |

---

## 7b. Repair and Resubmit

**Repair** occurs when:
- A mandatory DE.MESSAGE variable has no value in HANDOFF
- DE.FORMAT.PRINT/SWIFT record missing
- Page overflow on a NO-overflow field

**To resubmit** after fixing the root cause:
1. Fix the underlying config (e.g., add missing DE.FORMAT.PRINT record).
2. Open the `DE.O.HEADER` record for the delivery ID.
3. Set `DISPOSITION` to `Resubmit` and authorise.
4. Advice moves from `F.DE.O.REPAIR` back to unformatted queue; original error preserved in history.

**MSG.DISPOSITION REROUTE** (temporary address change):
1. Create record in `DE.ALTERNATE` (ID mirrors DE.PRODUCT level, ends with carrier sequence).
2. In `DE.O.HEADER` set `MSG.DISPOSITION=REROUTE`; system reads DE.ALTERNATE for new carrier/address/language/format/copies.

**DE.DISP.CONTROL** (automatic rule-based disposition):
- Numeric ID records evaluated in order at Mapping stage.
- Multiple conditions within same record joined by AND.
- First matching record wins (order by numeric ID = importance order).
- `STATUS` values: `HOLD`, `DELETE`, `WAIT HH:MM`, `REROUTE`, `RESUBMIT`, `RELEASE`, `PRINT`.
- Service `BNK/DE.DISP.TIMECHECK` releases timed holds (`HOLD 21:30` or `WAIT 06:00`).

Viewing mapped data: enquiry `DE.HANDOFF.DETS` (select by DELIVERY.REF).

---

## 7c. Soft Delivery (AA, LC, BL, MD, SW)

Soft delivery allows choosing advice type per activity/message-class combination.

| Application | Purpose |
|-------------|---------|
| `EB.ACTIVITY` | Pre-configured activity codes per module; ID = `<App>-<4digitCode>` e.g. `LC-2801` |
| `EB.MESSAGE.CLASS` | Generic names for application-specific message classes; links param table → EB.ADVICES |
| `EB.ADVICES` | For each activity code: lists message types, message classes, mapping keys, print formats to produce; ID same as EB.ACTIVITY |

`EB.ADVICES` key fields:
| Field | Notes |
|-------|-------|
| `MESSAGE.TYPE` | DE.MESSAGE ID to use |
| `MSG.CLASS` | EB.MESSAGE.CLASS record ID |
| `MAPPING.KEY` | DE.MAPPING record ID |
| `PRINT.FORMAT` | APPLICATION.FORMAT component of DE.FORMAT.PRINT ID |
| `EXTRA.ADVICE` | ID of another EB.ADVICES record to also read (additional advices) |
| `USE.RECORD` | ID of another EB.ADVICES record to read INSTEAD (alternative advices) |
| `DEAL.SLIP` | DEAL.SLIP.FORMAT record ID for deal slip generation |

Soft delivery flow: application logic calls `EB.HANDOFF(activityCode, messageClass)` → reads EB.ADVICES → for each matching advice calls `APPLICATION.HANDOFF` → same pipeline as hard delivery from that point.

Preview functionality: requires `ADDITIONAL.INFO=.PREVIEW` in PGM.FILE for the application → enquiry `DE.PREVIEW` → temporary message in `F.DE.PREVIEW.MSG`.

---

## 8. T24 Classic Inward SWIFT Flow

1. External interface → TCServer (appends `DECARRIER=SWIFT` prefix) → spawns tSS process.
2. `tSS` → `OFS.BULK.MANAGER` → `OFS.PROCESS.MANAGER` (detects `DECARRIER`) → `OFS.DE.REQUEST` → `OFS.DE.PROCESSING`.
3. `OFS.DE.PROCESSING` creates `DE.I.HEADER` record + Delivery Reference ID (starts with `R`).
4. Unformatted ID written to `F.SWIFT.IN.LIST`; unformatted message to `F.DE.I.MSG`.
5. Start service `BNK/SWIFT.IN` → runs `DE.INWARD` multi-threaded:
   a. Read DE.I.HEADER for carrier info.
   b. Call `DE.I.FORMAT.SWIFT.MESSAGE`.
   c. Read DE.MESSAGE by message type → get APPLICATION.QUEUE.
   d. If APPLICATION.QUEUE blank → default to FT; call INWARD.OFS.ROUTINE.
   e. If APPLICATION.QUEUE set → put message in `F.DE.I.MSG.<APP>`, call `<APP>.INWARD`.
   f. Call `OFS.GLOBUS.MANAGER` → creates T24 record in IHLD (hold) status.
6. DE.I.HEADER DISPOSITION updated to `OFS FORMATTED`.

DE.STP.REPAIR.PARM: repair parameters for STP; reverse company-specific record to bypass VIVEO repair in test.

---

## 9. Component File Registration

Every new method must be declared in `<PKG>.LocalDevelopments.component`:

**Handoff routine** (private, no params):
```
private method <pkg>De<App>Details () {
    jBC: <PKG>.DE.<APP>.DETAILS
}
```

**Document FUNCTION** (public REST endpoint):
```
@Response("")
@Path("/get/<endpoint>")
@GET
public method get<Name> : Docupilot:<docStruct>(
    @QueryParam("<paramName>")
    IN <paramName> string
)
{
    jBC: <PKG>.GET.<CATEGORY><NN>.<NAME>
}
```

**AA activity method** (public, with INOUT/OUT params):
```
public method <pkg>DeAaDetails (INOUT handOffRecord string, OUT errorMsg string) {
    jBC: <PKG>.DE.AA.DETAILS
}
```

---

## 10. Custom Carrier Outward Service

A GENERIC carrier gets its own outward service; `BNK/PRINT.OUT` does not process it.

- `BATCH BNK/<CARRIER>.OUT` — job `DE.OUTWARD` (data = carrier as required by the release).
- `TSA.SERVICE BNK/<CARRIER>.OUT` — `SERVICE.CONTROL = START` (or AUTO), `WORK.PROFILE` = the workload profile, `USER` = a valid T24 user.
- `TSA.WORKLOAD.PROFILE <CARRIER>` — `AGENTS.REQUIRED` (1 is enough for low volume).
- An agent must be running (`TSA.STATUS`); the service selects `F.<CARRIER>.OUT.LIST`.

Effect on `DE.O.HEADER`: UNFORMATTED → (service runs) → FORMATTED/ACK when the carrier routine
returns no error; carrier returns `STOP-<text>` → header to **Repair** with that text.

---

## 11. DE.MESSAGE.GROUP and DE.CUSTOMER.PREFERENCES (optional)

- `DE.MESSAGE.GROUP` — one record per *group*, not per transaction code. `MESSAGE.APP` is a
  multi-value list of `<MsgType>.<App>` entries: `900.FT`, `812.TT`, `910.ALL`, `950.ACN1`.
- `DE.CUSTOMER.PREFERENCES` — uses a message group to **generate DE.PRODUCT records** (customer
  preferences / alerts).
- DE routing itself reads **DE.PRODUCT**. If the DE.PRODUCT records for the message types are created
  directly (e.g. `<Company>.<MsgType>.ALL`), no message-group entry is needed for routing. Add the
  `<MsgType>.<App>` values to the group only when preferences must generate products for them.

---

## 12. Java Client for the Carrier

- Build the client jar and place it in `$TAFJ_HOME/ext` (restart the app server / TSA agents).
- Check the class resolves: `tShow -j <java.package>.<Class>` → shows the jar path.
- `EB.API <PKG>.<CLIENT>.CLIENT`: `SOURCE.TYPE = Java`, `JAVA.PACKAGE`, `JAVA.CLASS`, `JAVA.METHOD`
  (see §6). Call with `CALLJ` and handle `ON ERROR` (codes in §6).
- Keep URLs and credentials in `<PKG>.GATEWAY.PARAM`, not in the jar; mask them in logs and screenshots.

---

## 13. Troubleshooting (custom carrier)

| Symptom | Cause | Fix |
|---------|-------|-----|
| No DE.O.HEADER at all | Handoff not run (§3a checklist), no event-mapping record, or category not in list | Fix VERSION `EXC.INC.RTN`/VERSION.CONTROL, add mapping/category (till = 10001) |
| Header in Repair: `ERROR - Customer id not present` | DE.MAPPING maps a position to `CUSTOMER` and it is empty (till-to-till, internal-account postings) | Pass a default customer (bank/branch own customer from a parameter record) in that position when the transaction has none; it needs a PRINT DE.ADDRESS (auto-created with the CUSTOMER) |
| Header stays UNFORMATTED | `BNK/<CARRIER>.OUT` not started / no agent | Start the service; check TSA.STATUS |
| Header in Repair with `STOP-...` | Carrier routine returned an error (external token/API failure, licence, network) | Read the response/audit table; fix the external side; resubmit the header |
| Wrong language / company on the document | No customer on that side → blank language/company | Default company = transaction `CO.CODE`, language = `EB.SystemTables.getLngg()` |
| Document amounts/denominations 0 for withdrawals | Routine reads `DR.DENOM/DR.UNIT` only | Use `DENOMINATION/UNIT` when all `DR.UNIT` are 0 (de-code-patterns.md §9) |

---

## 14. Deployment Checklist (package / saved list)

Shared, once per carrier:
- Local tables: `EB.DEV.HELPER`, `PGM.FILE`, `FILE.CONTROL`, `STANDARD.SELECTION` for
  `<PKG>.DE.EVENT.MAPPING`, `<PKG>.GATEWAY.PARAM`, `<PKG>.DE.DOCU.RESPONSE`
- `TSA.WORKLOAD.PROFILE <CARRIER>`, `BATCH BNK/<CARRIER>.OUT`, `TSA.SERVICE BNK/<CARRIER>.OUT`
- `EB.API` for the carrier routine, the Java client and each handoff routine
- `VERSION.CONTROL <APP>` (auth routine), `DE.INTERFACE <IF>`, `DE.CARRIER <CARRIER>`
- `DE.MESSAGE.GROUP` / `DE.CUSTOMER.PREFERENCES` only if used (§11)
- Parameter record `<PKG>.GATEWAY.PARAM <CARRIER>` (environment-specific values — set per environment)
- Code: routines, component, and the Java jar (deployed separately to `$TAFJ_HOME/ext`)

Per document type:
- `VERSION <APP>,<VERSION>` (with `EXC.INC.RTN = YES`)
- `<PKG>.DE.EVENT.MAPPING <txn code>`
- `DE.MESSAGE <MsgType>`, `DE.MAPPING <MsgType>.<App>.1`
- `DE.FORMAT.XML <MsgType>.1.1.<LANG>` for every language
- `DE.PRODUCT <Company>.<MsgType>.ALL` (one per company that issues the document)

Company-specific records (DE.PRODUCT, parameter records) must be recreated or re-keyed for each
company and environment; check record IDs that contain a company code before promoting.

---

## 15. Test Checklist (per document)

1. Call the document data REST endpoint with a known transaction ID — HTTP 200, all fields filled.
2. Input and authorise a transaction through the document's VERSION.
3. `DE.O.HEADER` created: message type, mapping key `<MsgType>.<App>.n`, carrier `<CARRIER>.1`,
   company, language, customer, disposition.
4. Run/observe `BNK/<CARRIER>.OUT`; header moves to FORMATTED/ACK (or Repair with the reason).
5. Response/audit table holds the request and response for the delivery reference.
6. `DE.O.HISTORY` holds the sent message; the generated document matches the field mapping.
7. Repeat for each language, each company, and each side (DR/CR) that can trigger the document.
