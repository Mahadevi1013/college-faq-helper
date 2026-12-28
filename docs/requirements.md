# Requirements

## Functional Requirements

| ID | Requirement | Pass Test |
|---|---|---|
| R1 | A student can type a question on the web page. | Empty input shows a message. |
| R1 | Questions longer than 300 characters are refused. | 301 characters show a message. |
| R2 | A covered question is answered using the FAQ. | "When does the library open?" gets the correct answer. |
| R2 | The FAQ heading is displayed with the answer. | The heading "Library timings" is displayed. |
| R3 | An uncovered question receives an unknown reply. | "Who won the cricket match?" gets "I do not know. Please contact the office." |
| R4 | If AI cannot be used, the app shows the FAQ text itself. | Removing the API key still allows FAQ text to appear. |
| R5 | The API key is never stored in code or GitHub. | Search the repository for exposed secrets. |
| R6 | A health page shows that the app is running. | /health returns status ok. |

## User Stories

- As a student, I want quick answers so that I need not visit the office.
- As office staff, I want answers only from our FAQ so that rules stay correct.
- As a student, I want to see the source so that I can trust the answer.

Approved by: Shanmugapriya M
Date: 28-12-2026