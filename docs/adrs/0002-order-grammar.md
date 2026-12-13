# ADR 0002 | Order grammar

Date: 2026-12-12

Status: Accepted.

The order language must let a player specify an action unambiguously without requiring the parser to inspect a running game.
The [rules reference](../holford-agent-reference.md#2-order-language) defines the grammar and takes precedence over examples in the manual.
This record preserves the review of all 46 forms, the alternatives considered and the reasons for the rulings.

## 1. Commas separate fields, never digits

The manual uses commas both as thousands separators and as field delimiters.
In the old probe syntax, `1,234` could mean one planet or two.
Making the distinction depend on a space would let a formatting change alter a player's intent.

Use `25600` in orders, even if a report displays `25,600`.
Outside quoted text and comments, a comma always separates fields.

```text
colony 555, buy, 25600, STU, 0.01.
ship 31, probe, planet 1234.
ship 31, probe, planet 1, planet 234.
```

## 2. Quantity and item occupy separate fields

The manual combines quantities and items in transfers but separates them in market orders.
Use the same pair of fields in every lot, including each lot inside a setup order.

```text
colony 12, transfer, 100, METS, ship 45.
colony 12, buy, 100, METS, 0.01.
colony 12, sell, 100, METS, 0.02.
colony 12, assemble, 500, FCT-2, CNGD.
```

Reject `100 METS` as a lot.
Technology trades still omit quantity because they do not transfer a lot.

## 3. Every object reference carries its type

Requiring types only in ambiguous positions shortened some orders but made the spelling of a reference depend on the verb.
Use a [typed ID](../glossary.md) for the actor and every object reference except deposits.
For deposits, use `deposit` followed by the number on the acting colony's planet.
For example, `deposit 7` on two different planets identifies two different deposits.
This keeps the same object recognizable across orders and prevents ID collisions from changing the interpretation.

```text
ship 88, probe, planet 23.
ship 88, move, planet 23.
ship 88, move, stellium 23.
empire 7, control, planet 437.
planet 437, name, "Haven".
```

Types identify objects, not measurements.
Quantities, prices, technology levels and percentages retain their own numeric syntax.

## 4. Setup combines creation, transfer and assembly

Only `set up` can span lines.
Its `transfer` introduces one or more quantity and item pairs, and `end.` closes the order.
The new object has an [entity type](../holford-agent-reference.md#sites-and-setup) but no player-supplied permanent ID.
Use `SHP`, `OSC`, `ESC` or `EOC` for the type.
The special `trade station` designation establishes an `EOC` dedicated to trade.
The existing source has a typed ID.

The following illustrates syntax only and omits supplies required for an operational ship.

```text
set up, SHP, colony 29,
  transfer, 50000, STU,
            10000, FUEL,
            20, CNW,
  end.
```

An order can reference only objects that exist when the player submits it.
Later phases cannot target the new site that turn, even if the player predicts its ID.
This avoids temporary labels and advance ID reservations.

The 20 transferred CNW stay at the destination and supply the build crew first.
If construction requires 25 CNW and the source supplies the extra five, only those five return.

## 5. Canonical codes replace aliases

Use one canonical code per item and match it case-insensitively.
`STU` and `stu` are the same code.
`STUN`, `structural units` and inferred plurals are not alternatives.
The parser may suggest a correction but must not silently substitute it.

Report abbreviations alone cannot establish legal input.
The [canonical codes](../holford-agent-reference.md#canonical-codes) apply to both orders and reports.

The [unit suffix rules](../holford-agent-reference.md#unit-suffixes) depend on the base code, never on the numeric value.
For example, `PRO-2` means professionals of Race 2, `FCT-2` means factories at TL 2 and `TL-2` means the technology itself.
Only population codes allow an optional race number.
An omitted race means the player's own race, so `UEM` does not select every race at a mixed site.
By convention `UEM-0` selects the same population as `UEM`, not a distinct Race 0.
`UEM-14` is a race reference even though 14 exceeds the production TL range.

Cadres, resources, consumables and research points take no suffix.
All remaining units require a TL suffix.
Ships and colonies retain their typed IDs when their TL changes.

## 6. Numeric syntax and game limits are separate

Consume a period as part of a decimal only when it lies between digits and the number has no decimal point yet.
Reject signs, exponents, grouping commas and leading decimal points such as `.1`.

| Input | Tokens |
|---|---|
| `1.` | `<number:1> <period>` |
| `1.0.` | `<number:1.0> <period>` |
| `1..` | `<number:1> <period> <period>` |

The parser rejects the extra terminator in the last example.

| Field | Syntax | Rule |
|---|---|---|
| Object ID | Typed integer | Positive only. Go's zero value means no object. |
| Technology level | Integer | 1 through 10 inclusive. |
| Quantity | Positive integer | Every `<qty>` must be at least 1, including each setup lot. An idle count may be zero. |
| Price | Integer or decimal | Strictly positive. Round the lot total up to whole GOLD after multiplication. |
| Wage | Integer or decimal | Zero or more, no cap. Round the rate up to a multiple of 0.125 CNGD. |
| Percentage | Integer followed by `%` | Rations 0%–250%, idle 0%–100%, combat 1%–100%, inclusive. |
| Group and deposit references | Typed integers | Group IDs are game-wide. Deposit numbers range from 1 through 40 on each planet. |

Use `float64` for fractional values and calculations, including repeating fractions.
The three-decimal display limit applies only to reports, never to input precision or saved state.
For example, a wage of 0.1251 rounds up to 0.25, even though displaying the input first would hide the excess.

## 7. Quoted text, comments and whitespace

Match keywords, object types and codes case-insensitively while preserving the case of quoted content.
Double-quote names, messages and signatures.
Accept only `\"` for a literal quote and `\\` for a literal backslash.
Reject embedded line breaks and unsupported escapes, including `\n` and `\t`.
Trim surrounding whitespace and replace each internal whitespace run, including actual tabs, with one space.

```text
planet 437, name, "  The   \"New\"   World  ".
news, planet 437, "Visit https://example.com for prices.". // public notice
```

The name becomes `The "New" World` and the URL remains intact.
Outside strings, `//` starts a comment only at the start of a line or after whitespace.
As tokenization examples, accept `foo // bar` and reject `foo// bar`.
Neither fragment is a complete order.

## 8. Order boundaries provide recovery points

Require one ordinary order per line with a final period.
Skip blank lines and standalone comments.
Only setup can continue across lines, and even there a string cannot cross a line boundary.

```text
set up, SHP, colony 29,
  transfer, 50000, STU.
ship 89, move, planet 24.
```

Before engine processing, the parser reports syntax errors to the player and retains valid orders.
After an error, skip through the first terminating period followed by a newline and resume on the next line.
Here the setup lacks `end`, so reject the entire setup and resume with ship 89.
If EOF arrives before `end.`, reject the entire unfinished setup.
For diagnostics, retain the source, line, column, original text, error and expected syntax where useful.

## 9. Normalize phase order without reordering peers

The historical procedure can skip a misplaced order.
Rejecting the submission would also penalize players for ordering actions that the engine can classify itself.
Instead, assign each order to its phase and preserve its relative position among orders from the same submission in that phase.

For example, given a transfer, a probe and a second transfer, phase 7 receives both transfers in their original order and phase 11 receives the probe.
Keep [drafts and disbands](0004-allocations.md#8-later-orders-change-commitments) interleaved in file order during phase 14.
Keep the original submission for diagnostics.
The engine breaks ties across players with [deterministic rolls](0001-event-sourcing-analysis.md#6-a-stable-decision-path-makes-tie-breakers-reproducible) and applies actions sequentially.

## 10. Review by order family

Reject `assemble` and `disassemble` for every cadre code.
Use `draft` and `disband` for `CNW`, `SPY` and `TRN`.
`RBL` represents a percentage and cannot be drafted or disbanded.

| Phase | Orders | Forms | Review |
|---|---|---:|---|
| 1 | Bombard, invade, raid, support | 5 | Accept 1% through 100%. |
| 3 | Set up | 1 | Transfer CNW to retain them and use them first for construction. |
| 4 | Disassemble | 1 | The item determines whether a group target is required. |
| 5 | Build change, idle | 4 | Require the product's TL for levelled units and omit it for consumables. Idle names the group kind (factory, farm or mine) and sets the idle unit count directly or as 0% through 100% of the group. |
| 6 | Mining | 1 | Use the group ID and the planet-local deposit number. |
| 7 | Transfer | 1 | Require one comma-separated lot and a typed recipient. |
| 8 | Assemble | 1 | Match factories by product, mines by deposit number and farms by farm TL. |
| 9 | Buy, sell, permission | 5 | Technology trades use `TL-` and omit quantity. |
| 10 | Survey | 1 | The actor identifies the site. |
| 11 | Probe | 5 | Accept a planet list (planets only) or a single Stellium, Star, ship or colony target; execute repeated targets separately in order. |
| 12 | Espionage | 6 | Quantity precedes the verb. |
| 13 | Move | 2 | Distinguish planet and Stellium destinations. |
| 14 | Draft, disband | 2 | Apply each order before the next, regardless of cadre type. |
| 15 | Pay, ration | 2 | Pay USK, PRO or SLD. Accept 0% through 250% rations. |
| 18 | Control, un-control, name, permission to colonize | 7 | The colonization permission starts with the recipient proxy. |
| 22 | News | 2 | Distinguish planet and station destinations. |
| | Total | 46 | |

Diplomacy takes place outside the game and requires no order syntax.
The GM introduces players who both agree to exchange messages.
This does not change market or station news.
Submission metadata belongs in CLI documentation and adds no header production to the order language.

### Probe targets and repeated probes

Probe orders accept five target forms: a list of one or more `planet` references, or a single `stellium`, `star`, `ship` or `colony` reference.
Only the planet form accepts a list, and every item in that list must be a `planet`.
Single-target forms reject additional targets and cannot be mixed with planets in one order.

```text
ship 31, probe, planet 82, planet 84.
ship 31, probe, planet 82, planet 82.
ship 31, probe, stellium 17.
ship 31, probe, star 24.
ship 31, probe, ship 45.
ship 31, probe, colony 12.
```

With two probes available, `ship 31, probe, planet 82, planet 82.` uses both and records two observations.
Keep both occurrences even if the observations agree.
Repeated single-target probe orders likewise consume capacity separately and record their own observations.

### Assembly selects a group without a group ID

Extend the matching group at the site or create a new one if no match exists.
The [assembly rules](../holford-agent-reference.md#establishment-and-assembly) distinguish the TL of the equipment from the TL of its product.

| Order | Existing group | Result |
|---|---|---|
| `colony 12, assemble, 10, FCT-2, CNGD.` | FCT-1 making CNGD | Extend the CNGD group. |
| `colony 12, assemble, 10, MIN-2, deposit 7.` | MIN-2 on deposit 7 | Extend the deposit's sole mining group. |
| `colony 12, assemble, 10, MIN-2, deposit 7.` | MIN-1 on deposit 7 | Reject the TL mismatch. |
| `colony 12, assemble, 10, FRM-2.` | Only FRM-1 | Create a separate FRM-2 group. |

## 11. Separate parsing from game validation

```text
Submitted text
      │
      ▼
Parser              Tokens, fields, source positions and diagnostics
      │
      ▼
Static validation   Vocabulary, required fields, types and fixed bounds
      │
      ▼
Engine              Ownership, availability, permissions and resolution
```

For example, the parser can recognize `ship 88, move, planet 99999.` without loading a game.
The engine checks that both objects existed at submission and that the player still controls a ship that can reach the destination at execution.
This preserves the distinction between submitted intent and resolved outcomes described in [ADR 0001](0001-event-sourcing-analysis.md).

## 12. Accepted decisions

| # | Concern | Ruling |
|---:|---|---|
| 1 | Numeric grouping | Prohibit commas in numbers. |
| 2 | Quantity and item | Require a separating comma. |
| 3 | Object references | Always specify the type. |
| 4 | Case | Match language tokens case-insensitively. |
| 5 | Vocabulary | Use canonical codes without aliases. |
| 6 | Strings | Allow only escaped quotes and backslashes, prohibit newlines, trim and collapse whitespace. |
| 7 | Comments | Recognize `//` outside strings at line start or after whitespace only. |
| 8 | Ordinary orders | Require one per line and a final period. |
| 9 | Multiline orders | Permit setup only. |
| 10 | Execution order | Normalize by phase while preserving relative order within each phase. |
| 11 | Numbers | Require digits on both sides of a decimal point. Use `float64` for calculations and display at most three decimal places. |
| 12 | Metadata | Keep submission metadata and its documentation with the CLI. |
| 13 | Identity | Reserve zero for absence and reference only objects existing at submission. |
| 14 | Groups | Generate IDs from one increasing game-wide sequence without reuse. |
| 15 | Technology and trade | Require TL 1–10 and strictly positive prices. |
| 16 | Pay and rations | Allow uncapped nonnegative wages for USK, PRO and SLD and rations from 0% through 250%. |
| 17 | Recovery | Report errors outside the engine, resume after a period and newline, and reject incomplete setups in full. |
| 18 | Deposits | Use the planet-local deposit number (1–40) in orders. Reports normally hide internal deposit IDs. |
| 19 | Setup | Transferred CNW supply the build crew first and stay at the destination. |
| 20 | Trade and pay | Require whole buy and sell quantities. Round lot totals up to whole GOLD and wage rates up to eighths of CNGD. |
| 21 | Combat | Require 1% through 100% inclusive. |
| 22 | Assembly | Extend by product, deposit number or farm TL. Never mix TLs in a mine or farm group. |
| 23 | Quantities | Require positive integers for all order quantities. Prices, wages and percentages have separate rules. |
| 24 | Probes | Preserve every occurrence of a target, including duplicates. |
| 25 | Probe targets | Accept a list of planets (planets only) or a single `stellium`, `star`, `ship` or `colony` target. |
