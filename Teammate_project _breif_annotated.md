# Annotated Brief

## Objective

The objective of this project is to improve Agile delivery quality and backlog readiness using AI-assisted analysis integrated with Jira workflows.

The project demonstrates how AI can support Scrum Masters, Product Owners, QA teams, and Agile delivery teams in improving sprint planning and backlog refinement activities.

---

## Business Problem

Agile teams spend significant manual effort reviewing:

- user story quality
- acceptance criteria
- sprint blockers
- dependencies
- delivery readiness

Manual review processes are often repetitive, time-consuming, and inconsistent across teams.

---

## Proposed Solution

The project contains two AI-powered Agile delivery agents.

### Agent 1 - AI Delivery Intelligence Agent

Analyzes sprint and delivery data to identify:

- blockers
- dependencies
- sprint risks
- delivery health indicators

The agent generates AI-assisted delivery insights and sprint recommendations.

### Agent 2 - AI Backlog User Story Review Agent

Reviews Jira user stories for:

- completeness
- clarity
- acceptance criteria quality
- sprint readiness
- missing requirements

The agent generates AI-assisted backlog refinement recommendations and Jira review comments.

---

## Expected Benefits

- Faster backlog refinement
- Improved sprint readiness
- Early identification of sprint risks
- Reduced manual review effort
- Better delivery visibility
- More consistent Jira story quality

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| <u>OpenAI GPT-4o-mini</u> | AI-generated analysis [VENDOR / POSSIBLE TRANSFER] |
| <u>Jira API</u> | Jira story and sprint extraction [VENDOR / POSSIBLE TRANSFER] |
| JSON / CSV | Sample Agile delivery data |

---

## Human Oversight

Both AI agents operate with mandatory human review.

Scrum Masters and Product Owners review all AI-generated recommendations before making sprint-planning or backlog decisions.

The AI system acts only as an advisory support tool.

---

## Evidence Notes

- PERSONAL DATA: Jira user stories, sprint data, delivery data, user story quality, acceptance criteria, blockers, dependencies, recommendations, and review comments.
- SPECIAL CATEGORY: not stated in the brief and not clearly inferable from the brief alone.
- UNCLEAR / NEEDS CONFIRMATION: whether Jira content includes names, emails, comments, attachments, or other free-text fields that may contain personal or special-category data.
- <u>VENDOR / EU FLOW GAP: OpenAI GPT-4o-mini and Jira API are vendor-based data flows; the brief does not state hosting location, so whether data crosses an EU border is unclear.</u>
- <u>PURPOSE GAP: the use of Jira user stories and delivery data for AI-assisted analysis appears aligned with backlog refinement, but reuse for broader model training, monitoring, or other secondary purposes is not described and should be confirmed.</u>

---

## Current Status

Prototype / educational AI engineering project.
