<!--
CONTEXT FILE: Certifications in resourcing
Claude Code reads this file with the prototype code and docs/spec_certification_skills.md.

How to use this file
- The prototype is the source for UI labels, screens and flows.
- This file is the source for the problem, the users, the scope and the business rules
  that the prototype does not show.
- If the prototype and this file do not agree, do not select one. Add the difference to
  "Open questions" in the spec.
- Section 9 lists the terms that changed during design. Use the new terms.
-->

# Context: Certifications in resourcing

**Sources**

- Prototype: `certification-flow.html` (hub) and the four screens it tabs between
- Product spec: `docs/spec_certification_skills.md`, written from the built prototype
- Real product screens used as the visual reference: Settings › Skills,
  Settings › Team members, the New team member request modal, the resource
  approval split view

When the spec and this file do not agree, use this file. The spec describes what the
prototype does. This file describes what the feature must do.

## 1. Problem

Resource managers staff projects on role and availability. When the work also needs a
credential, the product cannot express it, so the requirement lives in spreadsheets and
in the resource manager's memory.

- People are staffed with lapsed credentials. Nobody checks expiry dates at the moment
  of allocation. A certificate that expires three weeks into a six-month booking looks
  the same as one that runs past the end.
- Compliance cannot be evidenced. When a client asks who on the engagement was
  certified, and whether the certificate was valid at the time, the answer is assembled
  by hand from files people keep themselves.
- The requirement never reaches the approver. A requestor who needs a certified person
  writes it in a note. The approver sees names and availability.

## 2. Users

| User | What they do |
| --- | --- |
| Admin | Defines certificates in the library, including their levels |
| Resource manager | Records which team member holds which certificate, with dates and proof |
| Requestor | States a certification requirement on a resource request |
| Approver | Staffs the request from the candidates who satisfy it |

An admin and a resource manager are often the same person. The split matters for
permissions, which are not yet decided. See section 10.

## 3. Success criteria

- A requirement stated on a request reaches the approver and filters the match list.
  No one re-checks it by hand.
- No one is staffed onto a booking their certificate does not cover for its duration.
- Who held what, at what level, with what evidence, can be answered without assembling
  it from personal files.
- A certificate that lapses mid-booking is caught by the system, not by a person
  reading dates in a spreadsheet.

## 4. Scope

**In scope**

- A certification library in Settings, with optional levels per certificate.
- "Manage Certifications" in the ⋮ menu on the Team Members page, and the drawer behind
  it: assigned certificates, and a form to add one with level, dates and proof.
- A certification requirement on a resource request: the certificate, an optional
  minimum level, and an optional validity date.
- Filtering the approver's match list on that requirement.

**Out of scope**

- Renewal workflow. No reminders, no renewal tasks, no approval chain for a lapsed
  credential. The data to drive them now exists.
- Verification. Proof is a file or a link. Nothing checks either against the issuing
  body, nothing reads the certificate number from a file, and no link is ever fetched
  to confirm it resolves.
- Changes to skills. Skills already exist and keep their behaviour. Certifications sit
  beside them in the same picker, not inside them.
- Reporting beyond the library count and the indicator on the team member row.
- Bulk import of existing assignments.

**Dependencies**

- Skills. Certifications share the resource request picker with skills and team member
  fields, and must not change how skills behave in it.
- The matching engine behind the approver's match list.
- File storage for proof documents, with the same access rules as other team member
  attachments. Link proof stores only the address.
- Team member records, including deactivation.

## 5. Terms

| Term | Meaning |
| --- | --- |
| Certificate | A credential defined once in the library, for example "ITIL Service Management" |
| Source | The issuing body, for example "AXELOS". Free text, display only |
| Level | One rung of a certificate's ladder, for example "Practitioner" |
| Flat certificate | A certificate with no levels. Held or not held |
| Laddered certificate | A certificate with two or more levels, ordered lowest to highest |
| Assignment | One team member holding one certificate, with level, dates and proof |
| Proof | Evidence attached to an assignment: an uploaded file, or a link to a verify page or badge |
| Requirement | A certification condition on a resource request |
| Minimum level | The lowest rung that satisfies a requirement. Means that level or above |
| Validity date | The date through which a certificate must stay unexpired to satisfy a requirement |
| Match | A candidate who satisfies every condition on the request |

## 6. Business rules

**Library**

1. A certificate has a name. The name is required. Section, description and source are
   optional. Source is free text and is never parsed.
2. A certificate may define levels. Levels are optional, and most certificates have
   none.
3. Levels are ordered. Position is the rank. The first level is the lowest, the last is
   the highest. There is no separate rank value to keep in step.
4. A certificate definition carries no expiry date. Expiry belongs to each assignment,
   because two people holding the same certificate expire on different days.
5. A certificate has a status of enabled or disabled.
6. Editing a certificate keeps its current status. A newly created certificate starts
   enabled.
7. Level rows left blank are discarded when the certificate is saved.

**Assignment**

8. A team member holds a given certificate at most once. The picker offers only
   certificates they do not already hold.
9. An assignment records the certificate, a level, an issue date, an expiry date and
   zero or more proof items.
10. Level is required if and only if the certificate defines levels. For a flat
    certificate the field does not appear.
11. The issue date and the expiry date are both optional.
12. A blank expiry date means the certificate never expires.
13. An expiry date earlier than the issue date is rejected at entry and not saved.
14. A proof item is either an uploaded file or a link. Both answer the same question and
    are held in one list. An assignment with no proof is valid, and is labelled as
    having none.
14a. A link is stored as entered, after normalising a bare domain to https. A value
     with no dotted hostname is rejected. The same link is not added twice. No link is
     fetched or validated.

**Assignment status**

15. Status is derived from the expiry date against today: valid when the expiry is more
    than 90 days away, expiring soon when it is within 90 days, expired when it has
    passed, and no expiry when the date is blank.
16. Status is for display. Matching compares dates directly and does not read status.

**Requirement**

17. A requirement names exactly one certificate.
18. A requirement may name a minimum level. The option is offered only for a laddered
    certificate, and means that level or above.
19. A requirement may require validity. It is required by default.
20. A validity date has a mode: the project end date, the budget end date, or a
    specific date.
21. Project end and budget end resolve from the selected project, and resolve again
    when the project's dates change.
22. A specific date entered by hand is never overwritten afterwards, including when the
    project's dates change.
23. Turning validity off clears the stored date, so a stale date cannot ride along on
    the request.
24. A new requirement starts at the lowest level with validity on at the project end
    date. A requirement starts permissive and is narrowed deliberately.

**Matching**

25. A candidate matches a requirement if and only if all three conditions below hold.
26. The candidate holds the certificate.
27. If the requirement names a minimum level, the rank of the level they hold is equal
    to or higher than the rank required. Rank is the position in the library's ladder.
28. If the requirement requires validity, their expiry date is on or after the resolved
    validity date. A blank expiry date always satisfies this.
29. A candidate who fails any condition is not shown in the match list. They are not
    greyed out and not annotated. Every row shown is approvable, and the count and the
    table always agree.
30. A candidate holding a laddered certificate with no level recorded fails any minimum
    level.
31. Changing a requirement clears a selected candidate who no longer matches, and
    disarms approval.

**Level order**

32. Changing the order of a certificate's levels changes who satisfies existing
    requirements, because order is the rank. The system does not warn today. See
    section 10.

## 7. Where certification data is used

All places below must read the assignment that is correct for the period in question,
and the ladder order that is current.

- Resource request: the requirement as stated, and the chip summarising it on the
  request list.
- Resource approval: the match list filter, the column header carrying the
  requirement, and the level and expiry shown on each matching row.
- Team Members page: the per-row indicator when a member holds an expired or
  soon-to-expire certificate.
- Certification library: the level chips, and the count of certificates in the section.
- Team member drawer: the assignment table, its derived status, and the proof link.

Not yet decided, and listed in section 10: whether proof is visible to the approver,
and whether certifications appear in reports or dashboards.

Placeholders have no certifications. A requirement filters real team members only.

## 8. Reference scenarios

Use these for acceptance criteria and edge cases. Unless stated otherwise, the ladder
is Foundation → Practitioner → Intermediate → Expert, and today is before every date
mentioned.

| Scenario | Action | Result |
| --- | --- | --- |
| Flat certificate, covered | Requirement: Salesforce Admin, valid till 31 Dec 2026. Member holds it, expires 1 Jun 2027. | Match. |
| Flat certificate, lapses early | Same requirement. Member's expires 20 Dec 2026. | No match. Not shown in the list. |
| Laddered, above | Requirement: ITIL, Practitioner or above. Member holds Expert. | Match. |
| Laddered, exact | Same requirement. Member holds Practitioner. | Match. Equal rank satisfies. |
| Laddered, below | Same requirement. Member holds Foundation. | No match. |
| Laddered, no level recorded | Same requirement. Member holds ITIL with a blank level. | No match. Treated as below any level. |
| Never expires | Requirement: valid till 31 Dec 2026. Member's expiry is blank. | Match. Something that never lapses satisfies any window. |
| Validity not required | Requirement: certificate only, validity off. Member's certificate expired 1 Jan 2026. | Match. |
| Project dates move | Requirement validity is project end. Project end moves from 20 Oct to 30 Nov. | The requirement now demands validity till 30 Nov, and the match list re-evaluates. |
| Specific date, project moves | Requirement validity is a specific 31 Dec. Project end moves. | Requirement unchanged at 31 Dec. |
| Level order changed | Requirement: Practitioner or above. Admin reorders the ladder to put Practitioner last. | Who matches changes. No warning is shown. |
| Expiry before issue | Assignment with issue 1 Jun 2026 and expiry 1 Jan 2026. | Rejected at entry. Nothing is saved. |
| Duplicate assignment | Member already holds PMP. Admin opens the add form. | PMP is not offered in the certificate list. |
| Link as proof | Admin pastes `credly.com/badges/abc` into the link field. | Stored as `https://credly.com/badges/abc` and listed beside any files. |
| Link not a web address | Admin pastes `not a url`. | Rejected inline. Nothing is added. |
| Every certificate held | Member holds all certificates in the library. | The list says so rather than showing an empty dropdown. |
| Filter tightened after selection | Approver selects a candidate, then raises the minimum level above that candidate's. | The selection is cleared and approval is disarmed. |
| Flat certificate, level requested | Requirement built against a flat certificate. | Not reachable. The level control is offered only for laddered certificates. |

## 9. Terms and decisions that changed during design

Earlier rounds of the prototype used the terms in the left column. The build uses the
right column. Use the new terms.

| Earlier | Build |
| --- | --- |
| Vendor name | Certification Source |
| "is held" as the condition for a flat certificate | "is true" |
| "Must stay valid through" | "Must stay valid till" |
| "Skills/Fields" section on the request | "Skills/Fields/Certifications" |
| Certifications nested under Skills in the picker | Certifications as a top-level picker section |
| An "Expires" yes/no field on the certificate definition | Removed. Expiry belongs to each assignment |
| A standalone page for creating a certificate | A right-hand drawer on the library page |
| Partial matches shown greyed out in the approver's list | Partial matches are not rendered at all |
| A free date field for the validity condition | A mode: project end, budget end, or a specific date |

## 10. Open questions

1. What happens when a certificate is disabled while people hold it and requests
   require it? Either existing assignments and requirements keep working and only new
   ones are blocked, or the requirement becomes unsatisfiable.
2. Should an expiring-soon candidate be visible to the approver with a warning, rather
   than excluded? Today they are excluded, because they fail the validity condition.
   This is the most consequential question here.
3. Should the approver see proof documents at the point of decision? Proof is captured
   but never surfaced where it arguably matters most.
4. Should the library warn, or block, when reordering levels that live requirements
   reference? Rule 32 says the change is silent today.
5. Who may edit the library, and who may assign a certificate to someone else? Can a
   team member add their own certificate and proof, and does that need approval?
6. Does the drawer record who added or changed an assignment, and when?
7. What are the limits on proof: file size, file type, and count per assignment? Who
   may download a file? Should link proof be restricted to an allowlist of issuer
   domains, and should a stored link be re-checked over time?
8. What happens to assignments when a team member is deactivated and later reactivated?
9. Does a certificate lapsing between request and approval notify the requestor, or is
   silent exclusion from the match list enough?
10. Do certifications appear in reports, dashboards or the availability filter, or only
    in the request and approval flow?
11. Is bulk import needed at launch? Most customers hold this in a spreadsheet today,
    and manual entry per person may block adoption.
12. Can a requirement name more than one certificate, with "any of" rather than "all
    of"? Today every requirement is an and.
