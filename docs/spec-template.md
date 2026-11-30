<!--
SPEC TEMPLATE
Used by the write-spec skill to produce docs/spec_<feature>.md.

Fill every section. Delete a section only if it genuinely does not apply, and say so
in Open questions rather than dropping it silently.

Rules that matter more than the structure:
- Describe only behaviour that exists in the prototype or is stated in the context
  file. Never invent a rule to fill a gap — put the gap in Open questions.
- Business rules belong in the context file. This spec states what the screens do and
  how the feature behaves. Where the two disagree, record the disagreement.
- Every table row should be checkable. "Handles errors gracefully" is not a spec.
-->

# <Feature name>

**<Product area> · Product spec**

<One or two sentences. What the feature lets someone do, end to end. No preamble.>

> Status: <Draft for review | Approved | Superseded> · <N screens> · <prototype state>

---

## Contents

<!-- One row per section. Anchors must resolve — check them. -->

| § | Section |
|---|---|
| 01 | [The problem](#01--the-problem) |
| 02 | [What this covers, and what it does not](#02--what-this-covers-and-what-it-does-not) |
| 03 | [Concepts and data model](#03--concepts-and-data-model) |
| 04 | [Screen one — <name>](#04--screen-one--name) |
| .. | <one section per screen> |
| NN | [<Core rules>](#nn--core-rules) |
| NN | [States and edge cases](#nn--states-and-edge-cases) |
| NN | [Decisions made, and why](#nn--decisions-made-and-why) |
| NN | [Open questions](#nn--open-questions) |
| NN | [What the prototype covers](#nn--what-the-prototype-covers) |

---

## 01 · The problem

<!-- From the context file, section 1. Concrete, not abstract. Name what goes wrong
     today and who it hurts. Three bullets is usually enough. -->

<Opening paragraph: what people do today and why it does not work.>

- **<Failure one.>** <Why it happens.>
- **<Failure two.>** <Why it happens.>
- **<Failure three.>** <Why it happens.>

<Closing sentence: what this spec changes.>

---

## 02 · What this covers, and what it does not

### In scope
- <Capability, one line each>

### Explicitly not in scope
- **<Thing>.** <Why it is out, and where it is picked up if anywhere.>

<!-- Out of scope is the more valuable half. An unstated exclusion becomes a
     disagreement during build. -->

---

## 03 · Concepts and data model

<!-- The objects and their fields. Where a modelling decision was contested or
     non-obvious, state it as a callout before the tables. -->

> **Core decision**
>
> <The one modelling choice everything else follows from, and why.>

### <Object> — <where it lives>

| Field | Type | Notes |
|---|---|---|
| `field` | type, required? | Constraints, defaults, what blank means |

<!-- Repeat per object. "What blank means" is load-bearing — say it. -->

---

## 04 · Screen one — <name>

<!-- One section per screen, in the order a user meets them. For each:
     where it lives, what it shows, what it does, and any rule the UI enforces.
     Tables for columns and fields; prose only for things a table cannot carry. -->

<Where it lives in the product.>

### <Table | Drawer | Modal>

| Column / Field | Shows / Behaviour |
|---|---|

### Validation
- <Rule enforced here, and why it is enforced here rather than later.>

> **Why <decision>**
>
> <Rationale for a non-obvious choice on this screen.>

---

## NN · Core rules

<!-- The logic that makes the feature work — matching, calculation, resolution order.
     Usually the most valuable section. Numbered, atomic, each independently testable.
     Follow with ONE worked example using the prototype's real seeded data. -->

<Opening line: when these apply.>

1. **<Rule.>** <Condition and consequence.>
2. **<Rule.>** <Condition and consequence.>

### Worked example

<Setup, with concrete values.>

| <Subject> | <Input> | <Input> | Result |
|---|---|---|---|

<Closing line naming the case that justifies the feature existing.>

---

## NN · States and edge cases

### <Derived state>

| State | Condition |
|---|---|

### Edge cases and their resolution

| Case | Behaviour |
|---|---|

<!-- Draw these from the prototype's actual branches, not imagination. Where the
     prototype does not handle a case, say "Undefined" and link to Open questions. -->

---

## NN · Decisions made, and why

<!-- Recorded so they can be challenged deliberately rather than rediscovered.
     Sources: the context file's changed-terms section, and the reasoning in commits.
     A decision with no reasoning is not worth a row. -->

| Decision | Reasoning |
|---|---|

---

## NN · Open questions

<!-- Things needing a decision before build. Order by consequence, not by section.
     Say which is the most consequential. Include every disagreement found between
     the prototype and the context file. -->

1. **<Question?>** <Options, and what each implies.>

---

## NN · What the prototype covers

| Capability | Prototype |
|---|---|
| <capability> | ✅ Built |
| <capability> | ⚠️ Mocked |
| <capability> | ❌ Not built |

### Prototype links

| Screen | File |
|---|---|

> **Caveat worth stating in any demo:** <the thing that will break if someone
> crosses between screens live, or any other honest limitation.>

---

*<One line on how the spec was produced — written from the built prototype, or ahead
of it. This tells a reader how much to trust it.>*
