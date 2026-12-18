# Certifications in Resourcing

**Resource Management · Product spec**

Define a certification once, record who holds it and until when, demand it on a
resource request, and staff only from people who actually satisfy it.

> Status: Draft for review · Four screens · Clickable prototype built

---

## Contents

| § | Section |
|---|---|
| 01 | [The problem](#01--the-problem) |
| 02 | [What this covers, and what it does not](#02--what-this-covers-and-what-it-does-not) |
| 03 | [Concepts and data model](#03--concepts-and-data-model) |
| 04 | [Screen one — Certification library](#04--screen-one--certification-library) |
| 05 | [Screen two — Assigning to a team member](#05--screen-two--assigning-to-a-team-member) |
| 06 | [Screen three — Requesting a certification](#06--screen-three--requesting-a-certification) |
| 07 | [Screen four — Approving against the requirement](#07--screen-four--approving-against-the-requirement) |
| 08 | [Matching rules](#08--matching-rules) |
| 09 | [States and edge cases](#09--states-and-edge-cases) |
| 10 | [Decisions made, and why](#10--decisions-made-and-why) |
| 11 | [Open questions](#11--open-questions) |
| 12 | [What the prototype covers](#12--what-the-prototype-covers) |

---

## 01 · The problem

Resource managers staff projects on role and availability. When the work also
demands a credential — an AWS-certified architect, a PMP project manager, ITIL at
Practitioner or above — the product has no way to express that requirement, so it
lives in spreadsheets, chat threads, and the resource manager's memory.

Three things go wrong as a result:

- **People are staffed with lapsed credentials.** Nobody is checking expiry dates
  at the moment of allocation.
- **Compliance can't be evidenced.** When a client or auditor asks who on the
  engagement was certified and whether that certificate was valid at the time, the
  answer is assembled by hand.
- **The requirement never reaches the approver.** A requestor who needs a
  certified person writes it in a note. The approver sees a list of names and
  availability.

This spec closes that loop end to end: the requirement is stated where the request
is made, and the approver's match list acts on it.

---

## 02 · What this covers, and what it does not

### In scope

- A certification library in Settings, with optional levels per certificate
- Assigning a certificate to a team member with level, dates, and proof — a file or a link
- Stating a certification requirement on a resource request
- Filtering the approver's match list on that requirement

### Explicitly not in scope

- **Renewal workflow.** No reminders, no renewal tasks, no approval chain for a
  lapsed credential. Flagged in [§11](#11--open-questions).
- **Verification.** Proof is a file or a link. Nothing validates either against the
  issuing body, and no link is fetched to confirm it resolves.
- **Skills rework.** Skills already exist and keep their behaviour. Certifications
  sit *beside* them, not inside them — see [§10](#10--decisions-made-and-why).
- **Reporting.** No "who holds what" dashboard beyond the library's count and the
  team member list.

---

## 03 · Concepts and data model

Three objects, and the relationship between them is where the design decisions
live.

> **Core decision**
>
> A certificate definition does **not** carry an expiry date. Expiry belongs to the
> person who holds it — two people with the same certificate expire on different
> days. The library describes *what a credential is*; the assignment records *what
> one person holds and until when*.

### Certificate — library

| Field | Type | Notes |
|---|---|---|
| `name` | text, required | e.g. "ITIL Service Management" |
| `section` | enum | Grouping in the library table |
| `description` | text | Shown as a tooltip to the team |
| `source` | text | Issuing body, e.g. "AXELOS". Free text, display only |
| `levels[]` | ordered list | **Optional.** Empty means the certificate is flat. Order is the ranking, lowest first |
| `status` | enabled / disabled | A disabled certificate cannot be newly assigned or required |

### Assignment — person ↔ certificate

| Field | Type | Notes |
|---|---|---|
| `certificate` | ref, required | One assignment per person per certificate |
| `level` | enum | Required if and only if the certificate defines levels |
| `issuedOn` | date | Optional |
| `expiresOn` | date | Optional. **Blank means never expires** |
| `proof[]` | files and links | Zero or more. Each item is a file (PDF or image) or a link to a verify page or badge |

### Requirement — on a resource request

| Field | Type | Notes |
|---|---|---|
| `certificate` | ref, required | |
| `minLevel` | enum | Optional, and only offered if the certificate has levels. Means "this level or above" |
| `validity.required` | boolean | Default on. Off means "holds it, expiry irrelevant" |
| `validity.mode` | project-end / budget-end / specific | The first two resolve from the project and stay correct when dates move |
| `validity.date` | date | Only when mode is `specific` |

---

## 04 · Screen one — Certification library

Lives at **Settings › Certifications**, following the same pattern as
Settings › Skills: a bordered section group with a count, and a table of rows with
drag handles, a status switch, and a per-row overflow menu.

### Table

| Column | Shows |
|---|---|
| Certificate name | With drag handle for reordering |
| Description | Muted, may be empty |
| Certification source | Issuing body |
| Levels | The ladder as chips in order, or an em dash for flat certificates |
| Status | Switch + `Enabled` / `Disabled` |
| ⋮ | Edit certificate · Delete |

### Create and edit drawer

Right-hand drawer, reused for both. Fields: **Certificate name** (required),
**Section name**, **Description**, **Certification Source**, then **Levels**.

Levels are behind a switch — *"This certificate is issued at more than one level."*
Switching it on reveals an ordered, numbered, draggable list seeded with two blank
rows. Blank rows are discarded on save.

> **Why opt-in**
>
> Most certificates are flat — PMP is just PMP. Forcing every certificate to answer
> "what are your levels?" adds a field that is empty most of the time. The switch
> keeps the common case to four fields.

> **Why order matters**
>
> Level order *is* the ranking — Expert outranks Foundation because it sits lower in
> the list. This is what makes "Practitioner or above" computable in
> [§08](#08--matching-rules). Reordering levels changes who matches existing
> requirements, so it is a consequential edit, not a cosmetic one.

Saving an edit **keeps the row's existing status** rather than resetting it — only
newly created certificates default to enabled.

---

## 05 · Screen two — Assigning to a team member

Reached from **Settings › Team members**, via a new **Manage Certifications** entry
in each row's overflow menu, alongside the existing View Details, Manage cost rate,
and Deactivate.

### Drawer

Lists the person's assigned certificates in a table — **Certificate** (with level
chip and proof link), **Issued**, **Expires**, **Status**, and a remove control.

### Add form

| Field | Behaviour |
|---|---|
| Certificate | Offers only certificates the person does not already hold; says so when none remain |
| Level | **Appears only when the chosen certificate has levels**, populated from that certificate's ladder. Re-resolves when the choice changes |
| Issue date | Optional |
| Expiry date | Optional. Blank means never expires |
| Proof | A file by click or drag and drop, or a link pasted into the field beside it. Both land in one list, each removable before saving |

### Validation

- An **expiry before the issue date** is rejected inline. It is a data error that
  would otherwise flow straight into the approver's filter.
- A certificate with no proof is labelled **No proof** rather than showing nothing
  — the unevidenced certificate is exactly what an audit looks for, and blank space
  hides it.

On the member list itself, a row carries a small indicator when that person holds
an expired or soon-to-expire certificate, so the problem is visible while scanning
rather than only after opening a drawer.

---

## 06 · Screen three — Requesting a certification

The existing **New team member** resource request modal gains a
**Skills/Fields/Certifications** section with a `+ Add` control beside the heading,
opening the three-panel picker: sections on the left, a checkbox list in the
middle, the running selection on the right.

> **Structural decision**
>
> **Certifications are a top-level section in that picker**, beside Skills and Team
> member fields — not a child of Skills. A certification is not a kind of skill: it
> has an issuing body, per-person dates, and documentary proof, none of which a
> skill has.

### Row shape

Every row follows the product's existing field pattern —
`checkbox · name · condition · value`:

| Case | Condition | Value |
|---|---|---|
| Certificate with levels | `is atleast` | Its own ladder |
| Certificate without levels | `is true` | None — ticking the row is the whole condition |
| Skill | `is atleast` | Beginner → Expert |

### Validity

Ticking a certificate reveals a sub-row beneath it: **Must stay valid till**, with a
checkbox and a mode — **Project end date**, **Budget end date**, or **Specific
date**. The first two resolve from the selected project and display the date they
land on; only *Specific date* opens a calendar.

> **Why modes, not a date field**
>
> A hand-typed date goes stale the moment the project moves. Tracking the project's
> own dates keeps the requirement correct without anyone revisiting it. A date
> edited by hand is never silently overwritten afterwards.

Unticking the checkbox drops the condition entirely — the request then asks only
that the person holds the certificate — and clears the date rather than leaving a
stale one riding along.

---

## 07 · Screen four — Approving against the requirement

The approver opens the request and sees the requirement stated in the left detail
panel as a chip — `ITIL · Practitioner+ · valid till 20 Oct 26` — and a match list
on the right.

The match column header carries the full requirement, and each matching row shows
the level that person holds and their expiry date, so the approver can see *why*
someone qualifies rather than trusting the filter blindly.

> **Architecture**
>
> **The list shows complete matches only.** A candidate failing any condition is not
> rendered at all — not greyed, not annotated. Consequently every row on screen is
> approvable, and the count and the table always agree.

The approver can also adjust the requirement themselves — the Add fields modal
exposes the certificate, an **At least** row for laddered certificates, and an
**Expires after** row that can be removed and re-added. Tightening the filter clears
a selection that no longer matches, so a candidate dropped by a filter change cannot
remain approvable.

---

## 08 · Matching rules

A candidate matches a certification requirement if and only if **all** of the
following hold. This is the heart of the feature; everything else is data entry.

1. **They hold the certificate.** An assignment exists linking that person to that
   certificate. No assignment → not a match.
2. **Their level is high enough.** Only evaluated when the requirement names a
   `minLevel`. Compare positions in the library's ladder:
   `rank(held) ≥ rank(required)`. Below it → not a match.
3. **It stays valid long enough.** Only evaluated when `validity.required` is on.
   `expiresOn ≥ resolvedDate`. A blank `expiresOn` (never expires) always passes.

### Worked example

Requirement: **ITIL Service Management · Practitioner or above · valid till
31 Dec 2026**, against a ladder of Foundation → Practitioner → Intermediate →
Expert.

| Person | Holds | Expires | Result |
|---|---|---|---|
| esswarapandian | Expert | 1 Jan 2028 | ✅ Match |
| Jhonty Rhodes | Practitioner | 1 Dec 2027 | ✅ Match |
| Pav Michalak | Intermediate | 20 Dec 2026 | ❌ Fails rule 3 — lapses mid-booking |
| heather Pertel | Foundation | 1 Sep 2027 | ❌ Fails rule 2 — below Practitioner |
| V K | — | — | ❌ Fails rule 1 — does not hold it |

Result: **2 relevant matches**. Note that Pav is excluded despite holding the
certificate at a sufficient level — his lapses three weeks before the requirement
needs it. That case is the entire reason the feature exists, and it is the one a
human scanning a spreadsheet reliably misses.

---

## 09 · States and edge cases

### Assignment status

Derived from `expiresOn` against today. Shown on the team member drawer, not used
directly by matching.

| State | Condition |
|---|---|
| Valid | Expires more than 90 days out |
| Expiring soon | Expires within 90 days |
| Expired | Expiry date has passed |
| No expiry | `expiresOn` is blank |

### Edge cases and their resolution

| Case | Behaviour |
|---|---|
| Certificate has no levels, requirement asks for a level | Not possible — the level control is only offered for laddered certificates |
| Person holds a laddered certificate with no level recorded | Treated as below any `minLevel`; fails rule 2 |
| Certificate never expires, requirement demands validity | **Passes.** Something that never lapses satisfies any validity window |
| Expiry entered before issue date | Rejected inline at entry |
| Project dates move after a requirement is set | Project-end and budget-end modes re-resolve. A hand-entered specific date does not change |
| Approver tightens the filter after selecting someone | Selection is cleared and Approve is disarmed |
| Level order is changed in the library | Existing requirements re-evaluate against the new order. **Unflagged today** — see [§11](#11--open-questions) |
| Certificate is disabled while a request requires it | **Undefined.** See [§11](#11--open-questions) |

---

## 10 · Decisions made, and why

Recorded so they can be challenged deliberately rather than rediscovered.

| Decision | Reasoning |
|---|---|
| Expiry lives on the assignment, not the certificate | Two holders of the same certificate expire on different days. A library-level expiry cannot express that |
| Levels are opt-in per certificate | Most certificates are flat; a mandatory field would be empty most of the time |
| Level order is the ranking | Makes "or above" computable without a separate rank field to keep in sync |
| Requirements default to the *lowest* level | A requirement should start permissive and be narrowed deliberately. Defaulting to Expert would silently exclude most of the team on a condition nobody consciously set |
| Validity is optional on a requirement | Some requests genuinely only need "has been certified at some point" |
| Validity tracks project dates by default | A typed date goes stale when the project moves; a tracked one does not |
| Certifications are a top-level picker section | They are a different entity from skills — issuing body, dates, proof |
| `is true`, not `is held` | "Held" read as jargon. A flat certificate is a boolean: you have it or you do not |
| Only complete matches are listed | Consistent with how matching already works in the product. Every row shown is approvable |
| Missing proof is labelled, not silent | The unevidenced certificate is the one worth spotting |

---

## 11 · Open questions

These need a decision before build. None are blocked by design work.

1. **Should an expiring-soon candidate be visible to the approver?** Today they are
   excluded, since they fail the validity condition. The alternative is showing them
   with a warning so the approver can make the call. This is the single most
   consequential open question here.
2. **What happens when a certificate is disabled** while requests require it and
   people hold it? Options: existing assignments and requirements keep working and
   only new ones are blocked; or the requirement becomes unsatisfiable.
3. **Should the approver see proof?** It is captured but never surfaced at the point of
   decision, which is arguably where it matters most. A link is cheap to show there; a
   file needs download permissions.
4. **Reordering levels silently re-evaluates live requirements.** Should the library
   warn, or block reordering when requirements reference the ladder?
5. **Who may edit the library?** Presumably an admin permission, but it is not
   specified.
6. **Expiry notifications.** Out of scope here, but the data now exists to drive
   them — does that belong in this release?
7. **Does a certificate lapsing between request and approval** need to notify the
   requestor, or is silent exclusion from the match list sufficient?
8. **Bulk import** of existing assignments — most customers have this in a
   spreadsheet today, and manual entry per person may block adoption.

---

## 12 · What the prototype covers

A clickable prototype exists for all four screens, built on the Rocketlane design
system and sharing one consistent data story end to end.

| Capability | Prototype |
|---|---|
| Library: create, edit, delete, enable/disable, levels | ✅ Built |
| Assignment: level, issue and expiry dates, validation | ✅ Built |
| Proof: file upload and link, listing, removal | ✅ Built |
| Request: level condition, optional validity, modes | ✅ Built |
| Approval: rank + expiry matching, complete matches only | ✅ Built |
| Shared library data across the four screens | ⚠️ Mocked |
| Proof visible to the approver | ❌ Not built |
| Persistence of any kind | ❌ Not built |

### Prototype links

| Screen | File |
|---|---|
| Hub — all four in tabs | `certification-flow.html` |
| ① Certification library | `certification-library.html` |
| ② Team members | `team-members.html` |
| ③ Resource request | `resource-request.html` |
| ④ Resource approval | `resource-approval.html` |

> **Caveat worth stating in any demo:** each screen holds its own copy of the
> certificate library. Adding a certificate in the library screen will not appear in
> the assignment screen's dropdown. Demo each screen's own flow rather than crossing
> between them live.
>
> Uploaded proof files live in browser memory only — link proof is just a string and
> behaves normally. Files survive tab switches but
> not a page reload, and nothing is uploaded anywhere.

---

*Draft spec · derived from the working prototype rather than written ahead of it, so
every behaviour described here has been built and exercised.*
