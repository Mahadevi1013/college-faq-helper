# Units of Work and Bolts

| Unit | What it builds | Requirements | Day | Done when |
|---|---|---|---|---|
| U1 | Web page, input checks and health page | R1, R6 | 17 | Pass tests R1, R6 |
| U2 | Find the right FAQ section | R2 | 18 | Search tests pass |
| U3 | AI answer from the relevant FAQ section only | R2, R5 | 19 | Answer shows source |
| U4 | Unknown questions, AI failure and limits | R3, R4 | 20 | Pass tests R3, R4 |

## Build Order

A bolt is one short work cycle:

1. Plan
2. Build
3. Test
4. Review
5. Save

Order matters:

U1 → U2 → U3 → U4.

Do not start a unit until the one before it passes.

## Approval

Approved by: Shanmugapriya

Date: 30-12-2026