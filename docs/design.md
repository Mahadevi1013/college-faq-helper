
# System Design

## 1. Application Flow

1. Student enters a question in the browser.
2. Flask server checks whether the question is empty or longer than 300 characters.
3. Server searches for the most relevant FAQ section.
4. If no section is found, display: "I do not know. Please contact the office."
5. If a section is found, send only that FAQ section to the AI model.
6. If AI is unavailable, display the FAQ section text as the answer.

## 2. Project Files

| File | Responsibility |
|---|---|
| app.py | Handles web page, API and health routes |
| service.py | Decides how to generate the reply |
| faq.py | Reads FAQ and finds the relevant section |
| ai.py | Calls the AI model |
| limiter.py | Limits AI calls per minute |
| data/faq.md | Stores approved FAQ content |
| templates/index.html | Displays the web page |
| static/style.css | Handles page styling |
| tests/ | Contains automated tests |

## 3. API Routes

| Route | Method | Purpose |
|---|---|---|
| / | GET, POST | Displays the web page |
| /api/ask | POST | Returns answer, source and mode as JSON |
| /health | GET | Returns application health status |

## 4. Design Decisions

- **Framework:** Flask because it is lightweight and easy to use.
- **FAQ Search:** Word matching because the FAQ is small.
- **AI:** AI receives only the relevant FAQ section.
- **API Key:** Stored in an environment variable, not in source code.
- **Database:** No database is required.
- **Privacy:** No student personal data is collected.

## 5. Answer Flow

Question → Input Validation → FAQ Search → AI Answer → Display Answer with Source

If no FAQ section is found, the application displays the unknown-answer message.
If AI is unavailable, the application displays the original FAQ text.
## 6. Approval

Approved by: Shanmugapriya M

Date: 30-12-2026

Status: Pending Guide Review