# CFU Checkpoints

## 1. Recognize

### Personal data present
- Jira user story content may contain personal data if names, usernames, email addresses, team roles, or issue history appear in tickets or exports.
- Sprint and delivery data may also contain personal data if linked to named staff members, assignees, reporters, reviewers, or comments.

### Special-category data
- No special-category data is stated in the brief.
- None is clearly inferable from the brief alone unless Jira tickets or delivery notes include health data, union membership, disciplinary data, accessibility information, or similar sensitive details.

### Cross-border flows
- The brief does not say where Jira, OpenAI, or any storage systems are hosted.
- An EU border crossing is possible if data is sent from an EU-based team or tenant to non-EU cloud services, but this cannot be confirmed from the brief alone.

## 2. Probe

### Question 1
What exact personal data fields are pulled from Jira, and are any comments, free-text fields, or attachments included in the analysis?

### Provisional answer
I would assume the system processes at least issue metadata and potentially free-text content, which increases GDPR risk because free-text fields may contain unexpected personal or sensitive data.

### Question 2
Where are the data, prompts, and model outputs stored, and which countries or regions host those services?

### Provisional answer
I would assume there may be international transfers if the project uses cloud services such as Jira or OpenAI outside the EEA, but I could not confirm the transfer path or safeguards.

### Question 3
What is the intended lawful basis and documented purpose for each use case, especially for processing Jira data through an AI model?

### Provisional answer
I would treat the likely lawful basis as legitimate interests or contract-related support for internal workflow, but that is only a provisional assumption and would need a proper balancing and purpose review.

## 3. Map Roles

### Likely controller
- The teammate's project owner or organization operating the Jira workflow is the most likely controller, because it determines why the data is collected and how the AI support tool is used.

### Likely processor(s)
- The AI service provider used for analysis, if it processes data only on documented instructions.
- Any hosting or infrastructure provider that stores or transmits the data on behalf of the controller.
- Jira itself may act as a processor or sub-processor depending on the deployment and contract model.

### Third-party vendors
- OpenAI GPT-4o-mini, if used for analysis.
- Jira API or Atlassian services, if used for extraction and storage.
- Any cloud, logging, or analytics provider in the data path.

### DPA requirement
- A DPA is likely required with any processor handling personal data on behalf of the controller.
- That includes the AI vendor, hosting provider, and any other outsourced service provider that can access personal data.

## 4. Find the Gaps

### Lawful basis
- Appears to be in place: the brief suggests an internal productivity and quality-improvement purpose.
- Appears missing: no explicit lawful basis is documented, and no balancing test or notice language is described.
- Cannot determine: whether the processing is based on legitimate interests, contract necessity, consent, or another basis.

### Purpose limitation
- Appears to be in place: the stated purpose is limited to Agile delivery quality and backlog readiness.
- Appears missing: no detail shows whether Jira data is restricted to that purpose only, and no retention or reuse limits are described.
- Cannot determine: whether ticket content is reused for model training, monitoring, or other secondary purposes.

### DPIA requirement
- Appears to be in place: human review is mentioned, which helps reduce purely automated decision-making risk.
- Appears missing: no DPIA is mentioned, and no risk assessment for scale, profiling, special-category data, or systematic monitoring is described.
- Cannot determine: whether the volume, sensitivity, or scope of data rises to the threshold for a DPIA.

### Automated decision-making
- Appears to be in place: the system is described as advisory only, with Scrum Masters and Product Owners making final decisions.
- Appears missing: no technical or policy detail confirms that outputs cannot trigger automated decisions.
- Cannot determine: whether any scoring, ranking, or filtering has legal or similarly significant effects on individuals.

### International transfer mechanism
- Appears to be in place: none stated in the brief.
- Appears missing: no SCCs, adequacy decision, EU hosting, or other transfer mechanism is described.
- Cannot determine: whether any transfer actually occurs, and if so, which mechanism supports it.
