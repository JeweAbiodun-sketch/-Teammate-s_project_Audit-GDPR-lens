# Personal Data Summary

| Data category | Source | Purpose(s) | Crosses EU border? | Special category? |
|---|---|---|---|---|
| Jira user story data, sprint data, and delivery data. The brief does not specify exact personal data fields. | Jira and related Agile delivery workflows. | Improve Agile delivery quality, backlog readiness, sprint planning, backlog refinement, and AI-assisted review of user stories and delivery data. | Not stated in the brief. Cross-border transfer cannot be confirmed from the brief alone. | Not stated in the brief. No special-category data is described or clearly inferable from the brief alone. |

# Role Map

| Entity | Role | Processing activity | DPA needed? |
|---|---|---|---|
| Client | Not stated in the brief. | The brief does not identify a client or controller by name. | Gap: cannot determine from the brief alone. |
| Builder (your teammate / their team) | Likely controller for the project, or processor if acting on a client's instructions. | Builds and operates the AI-assisted analysis for Jira workflows and delivery review. | Likely yes if processing personal data for another party, but the brief does not say whether a DPA exists or is required. |
| API / vendor (if any) | Vendor or processor if used for analysis or hosting. | OpenAI GPT-4o-mini for AI-generated analysis, Jira API for extraction, and any cloud or hosting provider used in the system. | Yes, for any vendor processing personal data on behalf of the controller. |

# Clarifying Questions Log

| Question | What you need to know | Why it matters for the compliance assessment | Provisional assumption if unanswered |
|---|---|---|---|
| What exact personal data fields are pulled from Jira? | Whether the system processes only issue metadata or also comments, attachments, usernames, emails, or other free-text content. | Affects data minimisation, purpose limitation, and whether sensitive data could be introduced accidentally. | I assume at least issue metadata and possibly free-text content are processed. |
| Where are the data, prompts, and outputs stored or processed? | Whether any part of the system uses EU or non-EU hosting, and which vendors are in the data path. | Affects international transfers, transfer safeguards, and processor mapping. | I assume there may be a transfer outside the EU if cloud services are used, but this is unconfirmed. |
| What is the lawful basis for processing? | Whether the project relies on legitimate interests, contract necessity, consent, or another basis. | Affects the lawfulness of processing under GDPR Article 6. | I assume the project may be relying on legitimate interests or internal operational necessity, but this is not documented. |
| Is any special-category data present or inferable from the tickets or delivery notes? | Whether health, union, biometric, or other sensitive data can appear in the workflow. | Affects GDPR Article 9 and whether heightened safeguards or a DPIA are needed. | I assume no special-category data is intended, but it could still appear in free-text fields. |
| Is the system purely advisory, or can it trigger decisions about people? | Whether AI outputs are used only for human review or can directly affect individuals. | Affects automated decision-making restrictions and DPIA risk. | I assume the system is advisory only because the brief says humans make final decisions. |
