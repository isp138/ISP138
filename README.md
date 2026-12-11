# ISP 138 Finance Agent Project

**Exploring Agentic AI Applications in the Indian Financial Services Industry**

| | |
|---|---|
| **Domain** | Finance and Financial Services (India) |
| **Project stage** | Initial research and ideation |
| **Final idea** | Not yet selected: three candidates under evaluation (to be locked at the end of the Session 2 afternoon schedule) |
| **Data policy** | Synthetic or appropriately authorised data only |

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Project Objectives](#2-project-objectives)
3. [Proposed Agent Ideas](#3-proposed-agent-ideas)
   - [Idea 1: LoanGuard](#idea-1-loanguard--msme-loan-early-warning-agent)
   - [Idea 2: PayRecon](#idea-2-payrecon--intelligent-payment-reconciliation-agent)
   - [Idea 3: ClaimWise](#idea-3-claimwise--insurance-claim-investigation-agent)
   - [Side-by-side comparison](#side-by-side-comparison)
4. [Proposed Technology Stack](#4-proposed-technology-stack)
5. [Team Members and Responsibilities](#5-team-members-and-responsibilities)
6. [Development Approach](#6-development-approach)
7. [Ethical Considerations and Human Oversight](#7-ethical-considerations-and-human-oversight)
8. [Current Project Status](#8-current-project-status)
9. [Future Plans](#9-future-plans)
10. [Planned Repository Structure](#10-planned-repository-structure)

---

## 1. Project Overview

This project explores how **Agentic AI** can support professionals in the Indian financial services industry. Unlike a chatbot that answers one question at a time, an AI agent can carry out a **multi-step workflow**: gather data from several sources, cross-check it, investigate anomalies, and produce a structured, explained recommendation.

We are focusing on finance workflows that are:

- **Repetitive**: the same checks are performed many times a day.
- **Document-heavy**: information is spread across statements, returns, invoices, forms and policies.
- **Investigative**: the answer requires comparing sources and following up on inconsistencies.
- **Decision-critical**: the outcome affects money, credit or customers, so a human must stay in control.

Three candidate applications have been identified across **lending**, **payments** and **insurance**. All three remain open. The final idea will be locked at the end of the Session 2 afternoon schedule, after further research and evaluation. If none of the three proves suitable, the team will refer to `Reserve Projects.md` on the course GitHub page.

**Guiding principle:** the agent investigates and recommends; a qualified human decides.

---

## 2. Project Objectives

- Explore practical applications of Agentic AI in the financial services industry.
- Identify finance workflows that are time-consuming, error-prone or slow to surface risk.
- Understand how AI agents can plan and carry out multi-step tasks using tools and data.
- Research existing solutions and identify gaps where an agent adds value.
- Build a working prototype that demonstrates an agent's capabilities on synthetic data.
- Design clear human-in-the-loop checkpoints so important financial decisions stay with people.
- Make the agent's findings explainable and traceable to source data.
- Learn collaborative software development using Git and GitHub.

---

## 3. Proposed Agent Ideas

Each idea below is described using the same five points: **target user**, **pain today**, **agent functionality**, **human decision** and **data**.

### Idea 1: LoanGuard – MSME Loan Early Warning Agent

**Domain:** Banking and Lending

**Target user**
Credit analysts and credit-monitoring teams in banks and Non-Banking Financial Companies (NBFCs) that lend to Micro, Small and Medium Enterprises (MSMEs).

**Pain today**
- Signs of borrower stress are scattered across bank statements, GST returns and repayment records.
- Manual review of each borrower's documents is slow, so monitoring is often periodic rather than continuous.
- By the time a missed payment is visible, the chance to act early (restructure, follow up, adjust limits) may have narrowed.
- A large MSME portfolio makes it hard for analysts to know which accounts to look at first.

**Agent functionality**
- Ingest borrower bank statements, GST return summaries and loan repayment history.
- Track cash-flow trends such as falling credits, rising debits and shrinking balances.
- Compare declared GST turnover with actual banking inflows to spot mismatches.
- Detect warning patterns such as cheque or mandate bounces, delayed repayments, unusual cash withdrawals and sudden changes in counterparties.
- Score and rank borrowers by level of concern.
- Generate an early-warning report for each flagged borrower, explaining each signal and linking it to the source records.

**Human decision**
The credit analyst reviews the report and decides whether to investigate further, contact the borrower, review the credit limit, or take no action. The agent does not change any account, limit or classification.

**Data**
Synthetic MSME bank statements, synthetic GST return summaries and synthetic loan repayment schedules. No real borrower data.

---

### Idea 2: PayRecon – Intelligent Payment Reconciliation Agent

**Domain:** Banking and Payments

**Target user**
Accountants, finance teams and payment-operations teams in businesses that collect payments through several channels.

**Pain today**
- Payments arrive through UPI, NEFT/RTGS/IMPS transfers, cards and payment gateways, each with its own report format.
- Payment references often do not match invoice numbers, so matching is done manually in spreadsheets.
- Partial payments, combined payments, gateway fees and refunds make amounts differ from invoices.
- Duplicate or missing payments are found late, which affects cash-flow visibility and month-end closing.

**Agent functionality**
- Read bank statements, invoice registers and payment-gateway settlement reports.
- Match payments to invoices using amount, date, reference and customer details, including one-to-many and many-to-one matches.
- Detect duplicate transactions, unmatched payments and unpaid invoices.
- Investigate differences in amount and suggest likely explanations (for example, gateway charges, a partial payment or tax deducted at source), with a confidence level.
- Produce a reconciliation report that separates matched items, suggested matches needing review and unresolved exceptions.

**Human decision**
A finance professional reviews suggested matches and exceptions, and approves any adjustment, refund, write-off or dispute. The agent does not post entries to the accounts or move money.

**Data**
Synthetic invoices, synthetic bank statements and synthetic payment-gateway transaction and settlement reports.

---

### Idea 3: ClaimWise – Insurance Claim Investigation Agent

**Domain:** Insurance

**Target user**
Claim-processing staff and claim-investigation teams in insurance companies.

**Pain today**
- Each claim involves several documents (claim form, policy, bills, reports, identity documents) that must be read and cross-checked.
- Missing documents are often discovered late, causing back-and-forth with the claimant and delays.
- Checking claims against policy conditions, exclusions and waiting periods is detailed manual work.
- Inconsistencies and possible fraud indicators can be missed when reviewers are handling high volumes.

**Agent functionality**
- Extract key details from claim documents, such as dates, amounts, parties and descriptions.
- Check the claim against the policy's coverage, limits, exclusions and waiting periods.
- Build a checklist of required documents and flag anything missing.
- Identify inconsistencies between documents (for example, dates, names or amounts that do not agree).
- Flag unusual patterns that may need further investigation, explaining why each was flagged.
- Generate a structured claim investigation summary for the reviewer.

**Human decision**
An authorised insurance professional reviews the summary and decides whether to approve, reject, request more documents or refer the claim for investigation. A flag from the agent is never treated as proof of fraud.

**Data**
Synthetic insurance policies, synthetic claim forms and synthetic supporting documents.

---

### Side-by-side comparison

| | **LoanGuard** | **PayRecon** | **ClaimWise** |
|---|---|---|---|
| **Domain** | Lending | Payments | Insurance |
| **Target user** | Credit analysts (banks and NBFCs) | Accountants and payment-ops teams | Claim processors and investigators |
| **Core task** | Spot early signs of borrower stress | Match payments to invoices | Verify claims against policy and documents |
| **Main output** | Ranked early-warning report | Reconciliation and exceptions report | Claim investigation summary |
| **Human decision** | Investigate, contact borrower or review limit | Approve adjustments, refunds or disputes | Approve, reject, request documents or investigate |
| **Data type** | Mostly structured (statements, GST, repayments) | Mostly structured (statements, invoices, gateway reports) | Mostly unstructured documents |

---

## 4. Proposed Technology Stack

The stack below is **proposed**. The final choices will depend on the idea selected and its technical requirements.

| Layer | Proposed technology | Purpose |
|---|---|---|
| Programming language | **Python** | Main language for the agent, data processing and tests |
| Development assistant | **Claude Code** | AI-assisted coding and development |
| Agent framework | **To be evaluated** (candidates include the Claude Agent SDK, LangGraph and CrewAI) | Orchestrating the agent's steps, tools and memory |
| Large language model | **To be evaluated** | Reasoning, extraction and report writing |
| Data handling | **pandas** (candidate) | Loading, cleaning and comparing financial data |
| Document extraction | **To be evaluated** (needed mainly for ClaimWise) | Reading PDFs and scanned documents |
| Interface | **To be evaluated** (for example, Streamlit or a command-line tool) | Letting a reviewer see findings and make decisions |
| Version control | **Git** | Tracking changes to the project |
| Collaboration | **GitHub** | Shared repository, code review and issue tracking |
| Data | **Synthetic financial datasets** | Testing and demonstration without real customer data |

---

## 5. Team Members and Responsibilities

| Team member | Responsibilities |
|---|---|
| Priyanshu Rupala | Repository management, finance-domain research and project development |
| Vishrut Patel | Finance workflow research, documentation and project development |

Responsibilities may be adjusted as the project progresses.

---

## 6. Development Approach

The project follows an **iterative** approach, so each stage can feed back into earlier decisions.

| Phase | Activity | Output |
|---|---|---|
| 1. Discover | Research the three candidate workflows and how professionals do them today | Research notes for each idea |
| 2. Compare | Review existing market solutions and identify gaps | Comparison of existing solutions |
| 3. Select | Evaluate the ideas against agreed criteria and choose one | Final idea and reasons for the choice |
| 4. Define | Write requirements and design synthetic datasets | Requirements and sample data |
| 5. Design | Plan the agent workflow, its tools and human checkpoints | Architecture and workflow diagram |
| 6. Build | Develop the prototype in small, tested steps | Working prototype |
| 7. Evaluate | Measure accuracy, reliability and limitations on test cases | Evaluation results |
| 8. Document | Record results, lessons learned and next steps | Final documentation and demo |

**Suggested criteria for selecting the final idea:**

- How clearly the problem and the user's pain can be shown.
- Whether realistic synthetic data can be created within the project timeline.
- How well the task suits a multi-step agent, rather than a single script or prompt.
- How easily the prototype's results can be measured.
- How clearly human oversight can be built into the workflow.
- Technical feasibility for the team.

**Working practices:**

- Use Git branches and pull requests for changes.
- Keep decisions and progress in a shared log.
- Never commit real or sensitive financial data to the repository.

---

## 7. Ethical Considerations and Human Oversight

Because this project operates in finance, accuracy, transparency and responsible data use are essential.

**Data protection**
- Only synthetic or appropriately authorised data will be used.
- No real personal or financial information will be uploaded to the repository or any public service.
- Any future use of real data would need to follow applicable Indian law, including the Digital Personal Data Protection Act, 2023, and the rules of the relevant regulator.

**Human oversight**
- The agent produces **recommendations, not decisions**.
- Every idea has a defined human decision point (see Section 3).
- The agent will not move money, change accounts, approve or reject claims, or alter credit limits.
- Reviewers can accept, reject or override every finding.

**Transparency and explainability**
- Each finding should state *why* it was raised and *which source data* it is based on.
- Confidence levels and known limitations should be shown alongside results.
- Agent actions and reviewer decisions should be logged for auditability.

**Fairness and harm prevention**
- Flags must be based on financial evidence, not on personal characteristics of borrowers, customers or claimants.
- Possible fraud or risk indicators will be presented as reasons to look closer, never as accusations.
- False positives (which can delay legitimate claims or payments) and false negatives (which can miss real risk) will both be measured during evaluation.

---

## 8. Current Project Status

**Overall status:** Initial research and ideation. Final idea not yet selected.

### Session 1 – Initial Setup and Research

| Course task | Status | Notes |
|---|---|---|
| Set up the first GitHub repository for the project | ✅ Done | Public repository `github.com/priyanshu131526/finance-agent-project` created, connected as `origin`, and first commit pushed to `main` |
| Add a README markdown file to the project | ✅ Done | This file |
| Research three possible finance-domain agent ideas | ✅ Initial research done | LoanGuard, PayRecon and ClaimWise (see Section 3) |

Other Session 1 work:

- Formed the team and allocated responsibilities.
- Configured Git and GitHub CLI.
- Began initial exploration of the use cases.

### Session 2 – Upcoming Activities

- Research the three proposed applications in more depth.
- Compare existing market solutions.
- If needed, review `Reserve Projects.md` on the course GitHub page for alternative ideas.
- **Lock the final project idea at the end of the Session 2 afternoon schedule.**
- Begin planning the agent architecture.

---

## 9. Future Plans

**Short term (after idea selection)**
- Record the selected idea and the reasons for choosing it.
- Create synthetic datasets for the selected use case.
- Design the agent workflow, including human review checkpoints.
- Build a first working version on a small set of test cases.

**Medium term**
- Add evaluation test cases and measure accuracy and reliability.
- Build a simple reviewer interface for viewing findings and recording decisions.
- Improve explanations and source references in agent reports.
- Document limitations and failure cases.

**Long term (beyond the prototype)**
- Explore extending the agent to the other two ideas, or combining capabilities across them.
- Investigate how the agent could connect to real systems safely, with proper authorisation.
- Gather feedback from finance professionals on usefulness and trust.

**Project vision:** to show how Agentic AI can move beyond simple question-answering and carry out useful, multi-step financial workflows, investigating problems and assisting financial professionals while critical decisions stay under human control.

---

## 10. Planned Repository Structure

The structure below is **planned**. Folders and files will be added as the project develops.

```text
finance-agent-project/
├── README.md          # Project overview (this file)
├── ideas.md           # Detailed notes on the candidate ideas
├── LOG.md             # Progress and decision log
├── data/
│   └── sample_data/   # Synthetic datasets only
├── src/               # Agent source code
└── docs/              # Design documents and research notes
```

---

*Project status: Initial research and ideation · Domain: Finance and Financial Services · Final project selection: end of Session 2 afternoon*

---

## Study Week To-Do

- Finish the **LoanGuard** research notes
- Review lecture slides for Session 2
- Draft the outline for my reflection note
