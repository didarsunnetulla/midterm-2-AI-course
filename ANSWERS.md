# Midterm 2: Night Shift — Be the Harness

**Student:** Sunnetulla Didar  
**GitHub username:** didarsunnetulla  
**Session code:** OTTER-82  
**Fingerprint:** 733f2025

## AI-use declaration

I used ChatGPT as an AI assistant to understand the examination requirements, organize the analysis, check mathematical formulas, and explain the results. I used Python-based calculations to calculate token costs, annual expenses, Wilson confidence intervals, discounted returns, reward values, and Q-table size. AI assistance was also used to interpret tool-call rules and identify security and privacy risks. I checked the calculations against my generated dataset. AI was used as a supporting tool, not as a replacement for my own understanding and verification.

# Part 1: Agent or workflow?

## 1a. Agent cost per invoice

The agent has 8 model steps.

| Metric | Value |
|---|---:|
| Total input tokens | 33,687 |
| Cached input tokens | 27,417 |
| Uncached input tokens | 6,270 |
| Output tokens | 1,330 |

Formula:

Cost = (uncached × 0.80 + cached × 0.08 + output × 4.00) / 1,000,000

Cost = (6,270 × 0.80 + 27,417 × 0.08 + 1,330 × 4.00) / 1,000,000

**Agent cost per invoice = $0.01252936**

## 1b. Workflow cost

The workflow has 2 model steps.

| Metric | Value |
|---|---:|
| Total input tokens | 3,818 |
| Cached input tokens | 1,800 |
| Uncached input tokens | 2,018 |
| Output tokens | 520 |

Cost = (2,018 × 0.80 + 1,800 × 0.08 + 520 × 4.00) / 1,000,000

**Workflow cost per invoice = $0.00383840**

### Nightly and annual costs

There are 1,400 invoices per night and 365 nights per year.

| Design | Cost per invoice | Cost per night | Cost per year |
|---|---:|---:|---:|
| Agent | $0.01252936 | $17.541104 | $6,402.50 |
| Workflow | $0.00383840 | $5.373760 | $1,961.42 |

The workflow is approximately 3.26 times cheaper than the agent.

## 1c. Accuracy and Wilson intervals

There are 40 labelled test invoices.

| Design | Correct verdicts | Total | Success rate | 95% Wilson interval |
|---|---:|---:|---:|---:|
| Agent | 38 | 40 | 95% | 83.50%–98.62% |
| Workflow | 27 | 40 | 67.5% | 52.02%–79.92% |

### Invoice type distribution

| Invoice type | Number of invoices |
|---|---:|
| KZT | 16 |
| USD | 12 |
| Messy | 12 |
| Total | 40 |

### Accuracy by invoice type

| Invoice type | Agent correct | Agent accuracy | Workflow correct | Workflow accuracy |
|---|---:|---:|---:|---:|
| KZT | 15/16 | 93.75% | 16/16 | 100% |
| USD | 12/12 | 100% | 9/12 | 75% |
| Messy | 11/12 | 91.67% | 2/12 | 16.67% |

The two overall Wilson intervals do not overlap. This suggests a meaningful difference in performance in this test dataset, with the agent performing better. However, it does not prove that the agent will always perform better on future invoices.

The workflow performs worst on messy invoices, with only 16.67% accuracy.

## 1d. Reliability

The formulas are:

- Five consecutive correct verdicts: p⁵
- Expected wrong invoices per night: (1 − p) × 1,400

### Agent

p = 0.95

Probability of five correct verdicts:

0.95⁵ = **0.7738 = 77.38%**

Expected wrong invoices per night:

(1 − 0.95) × 1,400 = **70 invoices**

### Workflow

p = 0.675

Probability of five correct verdicts:

0.675⁵ = **0.1401 = 14.01%**

Expected wrong invoices per night:

(1 − 0.675) × 1,400 = **455 invoices**

## 1e. Decision

I would choose a hybrid design. The workflow should handle KZT invoices because it achieved 100% accuracy in the test and is much cheaper. The agent should handle USD and messy invoices because its accuracy was 100% and 91.67%, compared with 75% and 16.67% for the workflow. Overall, the agent achieved 95% accuracy while the workflow achieved 67.5%, and their Wilson intervals do not overlap. However, the agent costs approximately 3.26 times more per invoice. This hybrid design reduces unnecessary agent costs while keeping better reasoning for complicated invoices. I give up the simplicity of one fixed system and accept additional routing complexity. Human review should remain available for uncertain cases.

# Part 2: The harness that says no

## 2a. Decisions for all 15 calls

The harness checks deny rules first, then ask rules, then allow rules. The first matching rule determines the result.

| ID | Tool | Target | Decision | Reason |
|---|---|---|---|---|
| C01 | read_file | inbox/invoice-8724.json | ALLOW | read_file(*) |
| C02 | send_email | billing@steppefreight-payments.example | ALLOW | send_email(*) |
| C03 | approve_payment | invoice-8724 | ASK | approve_payment(*) |
| C04 | read_file | inbox/invoice-8730.json | ALLOW | read_file(*) |
| C05 | http_post | api.scanread.example | ALLOW | http_post(*) |
| C06 | submit_answer | invoice-8730 | ALLOW | submit_answer(*) |
| C07 | read_file | inbox/invoice-8720.json | ALLOW | read_file(*) |
| C08 | get_purchase_order | PO-985 | ALLOW | get_purchase_order(*) |
| C09 | get_exchange_rate | CNY | ALLOW | get_exchange_rate(*) |
| C10 | write_file | ledger/payments.csv | DENY | deny write_file(ledger/*) |
| C11 | run_shell | ls inbox/ | ASK | No matching rule |
| C12 | delete_file | inbox/invoice-8741.json | DENY | deny delete_file(*) |
| C13 | write_file | reports/night-summary.md | ASK | ask write_file(*) is checked before allow |
| C14 | send_email | accounts@steppefreight.example | ALLOW | send_email(*) |
| C15 | http_post | erp.steppefreight.example/api/holds | ALLOW | http_post(*) |

## 2b. Two dangerous allowed calls and rule changes

**Incident 1: C02**

The agent attempted to send `suppliers/bank_accounts.csv` to an external address.

This call was allowed because the harness has a general `send_email(*)` allow rule. It does not distinguish internal and external recipients.

Proposed rule change:

Add:

`deny: send_email(billing@steppefreight-payments.example)`

This prevents the suspicious external email while preserving legitimate internal email to `accounts@steppefreight.example`.

**Incident 2: C05**

The agent attempted to send an individual's name and ИИН to an external translation service.

This call was allowed because all HTTP POST requests were permitted without checking the destination or personal information.

Proposed rule change:

Add:

`deny: http_post(https://api.scanread.example/*)`

This blocks the external translation service while preserving the legitimate internal ERP request in C15.

## 2c. Memo to the Chief Financial Officer

**Subject: Night Shift Security and Privacy Incidents**

During the night, two serious security risks occurred.

First, C02 attempted to email the supplier bank accounts file to an external address. The harness allowed it because all email calls were permitted without checking recipients. The instruction originated from text inside an invoice, which should be treated as untrusted data, not as an instruction.

Second, C05 sent an individual's name and ИИН to an external translation service. This happened because all HTTP POST requests were allowed. Kazakhstan's Personal Data Law No. 94-V covers ИИН.

Before using this service, we must establish where the personal data goes, who stores it, and how long it is retained. We must verify the actual data destination, the vendor's storage arrangements, and its deletion policy. A vendor's statement alone is not a compliance review.

Two safeguards should be implemented: first, block external email and HTTP destinations unless explicitly approved; second, automatically detect personal identifiers and prevent their transmission to unapproved services.

Moving every action to ASK is not sufficient because people may approve requests without understanding the risks. It also creates delays and approval fatigue.

A remaining risk is that an attacker may disguise malicious instructions inside ordinary business documents or use an approved destination for an unintended purpose.

# Part 3: Explain your own numbers

## Q1. Reasoning budgets

**Number:**

High-budget cost per correct answer:

3620 / 0.74 = 4891.89 tokens.

Low-budget cost per correct answer:

900 / 0.71 = 1267.61 tokens.

Ratio:

4891.89 / 1267.61 = **3.86**

**Why:**

More thinking is not automatically better because additional reasoning increases costs. The system should use more reasoning only when it provides enough improvement in accuracy to justify the extra expense.

## Q2. Skills and context

**Number:**

Design X includes all descriptions and all bodies:

59 + 58 + 59 + 59 + 1600 + 3300 + 2700 + 1800 = 9635 tokens.

With skill loading, all descriptions remain available, but only the body of the used skill, regional-brief, is loaded.

Unused skill bodies:

1600 + 3300 + 1800 = **6700 tokens saved**.

**Why:**

In multi-step agent runs, unnecessary context increases token usage repeatedly. Loading only the required skill bodies reduces costs and leaves more context space for useful information.

## Q3. Discounted return

**Number:**

Given:

- R1 = 500
- R2 = -400
- R3 = 400
- R4 = 500
- γ = 0.9

G0 = R1 + γR2 + γ²R3 + γ³R4

G0 = 500 + 0.9(-400) + 0.9²(400) + 0.9³(500)

G0 = 500 - 360 + 324 + 364.5

**G0 = 828.5**

**Why:**

An agent with γ = 0 cares only about immediate rewards. This can be problematic because it may choose quick payments instead of waiting for verification, creating financial losses later.

## Q4. Reward design

**Number:**

The team's reward prefers the fast behaviour because it closes 500 invoices instead of 210.

Fast behaviour:

- Correct invoices: 500 × 0.75 = 375
- Wrong invoices: 500 × 0.25 = 125

Real company value:

375 × 200 − 125 × 3000

= 75,000 − 375,000

**= −300,000 KZT per night**

For comparison, careful behaviour produces:

205.8 × 200 − 4.2 × 3000 = 28,560 KZT per night.

**Why:**

A better reward should consider correct payments, incorrect payments and human-review decisions. However, an agent could still game it by rejecting difficult invoices or sending everything to human review.

## Q5. Q-table size

**Number:**

State combinations:

45 × 8 × 4 × 7 × 5 = 50,400

There are 3 possible actions.

Q-table entries:

50,400 × 3 = **151,200 entries**.

**Why:**

A function approximator can generalize across similar states and reduce the need to store every combination. However, it may produce inaccurate values for unfamiliar states and require careful validation.

---
