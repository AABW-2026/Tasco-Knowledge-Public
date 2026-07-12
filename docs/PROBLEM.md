# The challenge: AI Workspace — Enterprise Knowledge & Secure AI Search

This is the official problem AWA answers, part of the **Tasco Mobility track** at Agentic AI Build
Week 2026. It is reproduced here in condensed form so readers of this repository understand what the
solution was built against. The framing and requirements below are the sponsor's; the solution is
ours (see [`../README.md`](../README.md)).

## Problem statement

Organizations generate large volumes of documents, policies, procedures, reports, and operational
knowledge. Employees struggle to quickly find accurate information: knowledge is scattered across
systems, important information goes underused, onboarding and decision-making are slow, and keyword
search often fails to return relevant answers. At the same time, sensitive information must stay
accessible only to authorized users.

The challenge: **how might we use AI to help employees securely access organizational knowledge,
find information faster, and make better decisions, while ensuring data security and compliance?**

The platform context is *My Tasco*, an internal-only AI workspace. Unlike a consumer application, it
must enforce enterprise-grade security, access control, and governance.

## Security classification

- **Public** — available to all employees (for example, a company introduction).
- **Internal** — internal use only (for example, a travel policy).
- **Confidential** — department-specific (for example, salary bands or a product roadmap).
- **Restricted** — executive only (for example, a financial forecast or M&A plans).

## Access control matrix

| Role | Company knowledge | Own department knowledge | Executive knowledge |
|---|---|---|---|
| Employee | Yes | Yes | No |
| Manager | Yes | Yes | No |
| Director | Yes | Yes | No |
| Executive | Yes | All departments | Yes |

## Expected deliverables

- **Knowledge platform** — enterprise document management and retrieval.
- **AI search** — natural-language search across enterprise documents.
- **AI assistant** — AI-generated answers grounded in enterprise knowledge.
- **Access control layer** — permission-aware retrieval and responses.
- **Demo** — a working prototype demonstrating the key scenarios.

## Submission requirements

- A presentation deck covering problem, solution, architecture, and results.
- A live or recorded demonstration.
- A source-code repository and a README with setup and technical overview.
- At least 10 example questions and answers.
- At least 5 permission test cases.
- An explanation of how access control is enforced.

## Example questions from the brief

- Onboarding: What is the probation period policy?
- Leave: How many annual leave days do employees receive?
- Expenses: How do I submit a travel expense claim?
- Product: What is the product release process?
- Engineering: How do I request a new development environment?
- Compliance: What is the data retention policy?
- Executive: What are the strategic priorities for next year?

Each of these must return the right answer *only* to a user cleared to see the underlying document,
which is exactly what AWA's perimeter-before-retrieval design enforces.
