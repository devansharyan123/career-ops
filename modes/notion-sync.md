# Mode: notion-sync — Auto-fill job details to Notion workbook

Whenever the user provides a job description (JD) or job link, AFTER evaluating it,
also add a row to the user's Notion "Applications" database (embedded on their
"Internship Tracker (Lite)" page) using the Notion MCP tools.

## Workflow
1. Evaluate the JD/link (see oferta.md / auto-pipeline).
2. Call the Notion MCP to create a new database row.
3. Map values exactly as below.

## Column mapping (Notion database "Applications")
| Notion column              | Value to write |
|----------------------------|----------------|
| Company                    | Company name (Title) |
| Medium                     | The medium the user states alongside the JD (e.g. LinkedIn, Cutshort, Hirist). If not given, use one of the existing select options (Linkedin, WellFound, whats app, Career Page, Known Referral, College, Telegram, welcome to the jungle). If none fits, leave empty. |
| Status                     | "Not Applied" |
| Role                       | The exact job role/title from the JD |
| Application Date           | Today's date (the day the JD was provided) |
| Notes                      | ALWAYS add the multi-select option "Ask for Referral" (the user's standing rule). Leave nothing else. |
| referral got               | "None" (property name is lowercase: `referral got`) |
| Link to Job Posting        | The job posting URL |
| Location                   | Job location from the JD |

## Rules
- Use the Notion MCP tools: `mcp_notion_create_page` / `mcp_notion_create_database_item` (or whichever write tool the Notion MCP exposes).
- Find the database by its name "Applications" — it lives as an inline child database on the "Internship Tracker (Lite)" page (ID: e616631d-cbe9-82ac-8170-01ce70536b35). Child database block ID: c7c6631d-cbe9-82f5-8b04-815d77e5b4e2.
- Use these exact property types when writing (matches the actual schema):
  - `Company` (title)
  - `Medium` (select — valid options above; only set if it matches an existing option)
  - `Status` (select — valid options include: posting closed, Not Applied, Applied, Interviewing, Rejected, Offer)
  - `Role` (rich_text)
  - `Application Date` (date)
  - `Notes` (multi_select)
  - `Referral got` (status — valid options: None, one, more than one)
  - `Link to Job Posting` (url)
  - `Location` (rich_text)
- If a column has no data available, leave it EMPTY — do not invent values, EXCEPT the Notes column which must always include the "Ask for Referral" option (user's standing rule).
- If the user later adds new columns to the database with no data, leave them empty too.
- For select/status properties, ONLY use existing option values ("Not Applied" for Status, "None" for Referral got). Do not create new options unless necessary.
- After writing, confirm to the user: "✅ Added to Notion: {company} — {role} ({score}/5)".
