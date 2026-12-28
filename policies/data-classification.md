4. Data Classification Policy
Purpose: Define how data is labeled, stored, and protected based on sensitivity.
Class	Examples	Handling
Public	Marketing pages, press releases	No restriction
Internal	Internal wikis, team docs	Internal staff only
Confidential	Financial reports, product roadmap	Restricted access, encrypted at rest
Restricted	Customer personal data, credentials, production secrets	Named access only, encrypted, logged, never shared by email
Requirements:
• Data owners label documents in Google Workspace using the classification tags.
• Customer data must stay in approved AWS regions and encrypted storage.
• Secrets must never be committed to GitHub. Use a secrets manager.
• Data retention and deletion follow the schedule owned by the data owner.
