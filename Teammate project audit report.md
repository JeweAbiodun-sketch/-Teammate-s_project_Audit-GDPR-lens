# Audit Report

## Section 1: System Summary

This system is an AI-assisted Agile delivery tool that uses Jira data to support backlog refinement and sprint planning. It reviews user stories and sprint or delivery information to identify blockers, dependencies, sprint risks, and story-quality issues such as missing requirements or weak acceptance criteria. It produces AI-generated recommendations and review comments, while final decisions stay with Scrum Masters and Product Owners. The brief does not specify the exact personal data fields processed, so it is unclear whether the system uses only issue metadata or also free-text content.

## Section 2: Data and Role Map

The brief identifies Jira user story data, sprint data, and delivery data as the main inputs. It does not specify exact fields, so names, usernames, email addresses, comments, or attachments may be involved, but that is not confirmed. No special-category data is stated, and none can be confidently inferred from the brief alone.

The controller/processor split is not named explicitly. The teammate's team looks like the likely controller because it decides why and how the data is used. OpenAI GPT-4o-mini and the Jira API are the named vendors, and any hosting or cloud provider in the data path would also be a processor or sub-processor if it handles personal data. The brief does not say where these services are hosted, so EU or non-EU transfer issues cannot be confirmed from the brief alone.

## Section 3: Compliance Findings

### Finding 1 - Lawful Basis
Severity: Blocking
Description: The brief states the project purpose, but it does not identify any lawful basis under GDPR Article 6. A business purpose alone is not enough.
Recommended action: Decide and document the lawful basis for Jira extraction, AI analysis, and any storage or logging.
Escalation needed? Yes - to the controller or project owner, and the privacy or DPO function if one exists.

### Finding 2 - Processor Contracts and DPA Coverage
Severity: Blocking
Description: The brief names OpenAI GPT-4o-mini and the Jira API, so personal data may be shared with vendors. It does not say whether the required vendor terms or DPAs are in place.
Recommended action: Confirm each vendor's role, verify whether personal data is transmitted, and put the necessary DPA or equivalent terms in place before live processing.
Escalation needed? Yes - to procurement, legal, the controller, and the security or privacy lead.

### Finding 3 - International Transfers
Severity: Significant
Description: The brief does not state where Jira, OpenAI, or any storage service is hosted. Cross-border transfers may occur, but the path and safeguard mechanism are not documented.
Recommended action: Map the full data flow, confirm whether any personal data leaves the EEA, and document the transfer mechanism if needed.
Escalation needed? Yes - to the controller, legal or privacy counsel, and any vendor-management owner.

### Finding 4 - DPIA and Data Minimisation
Severity: Significant
Description: The system performs AI-assisted review of Jira content, but the brief does not explain data volume, included fields, special-category exposure, or retention limits. A DPIA trigger cannot be ruled out.
Recommended action: Run a DPIA screening, define the exact fields processed, exclude unnecessary inputs, and document retention and reuse limits.
Escalation needed? Yes - to the controller, DPO or privacy lead, and product owner.

### Finding 5 - Automated Decision-Making Safeguard
Severity: Minor
Description: The brief says the AI system is advisory only and that humans make the final decisions. That reduces Article 22 risk, but the controls are not documented.
Recommended action: Document the human-review workflow and confirm that AI outputs do not produce binding decisions.
Escalation needed? No.

## Overall Recommendation

Do not proceed. One or more blocking findings are present, so the issues must be resolved before any personal data is processed. The brief does not identify a lawful basis for processing, and it also does not confirm that the required vendor contracts or DPAs are in place for the named AI and Jira services. Those gaps are fundamental to lawful processing under GDPR and cannot be treated as post-launch cleanup. The international transfer path is also undocumented, which reinforces the need to complete the privacy, vendor, and transfer checks before go-live.
