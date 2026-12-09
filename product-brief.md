## Product Name and One-Line Description

**Product name:** VerifyNow AI

**One-line description:** VerifyNow AI is an AI-assisted case investigation workspace for Nigerian identity-verification operations teams that explains ambiguous NIN/BVN verification results, gathers relevant evidence, and recommends the next review action.

## Target Users

### Persona 1: Identity Verification Operations Analyst

- **Role:** An operations analyst at a Nigerian fintech, bank, or identity-verification provider who reviews cases that an automated NIN/BVN check cannot confidently resolve.
- **Technical context:** Uses a web-based dashboard, verification-provider responses, customer-submitted documents or screenshots, internal case notes, and standard status labels. They are comfortable with business software but are not expected to write code or understand every provider's technical response format.
- **Pain point:** A case may fail or return inconsistent information for several reasons: a name may be ordered differently, a date may be mistyped, a provider may return an unclear error, or submitted evidence may be incomplete. The analyst must manually compare information across screens and decide what to do next. This creates slow reviews and inconsistent explanations.

### Persona 2: Compliance or Risk Team Lead

- **Role:** A team lead responsible for review quality, escalation decisions, and ensuring that analysts follow the organisation's verification procedures.
- **Technical context:** Works with a case-management dashboard, review queues, policy documents, audit notes, and team performance reports. They need traceable explanations and cannot rely on an unexplained AI decision.
- **Pain point:** The lead has to resolve difficult cases and coach analysts, but case notes often lack a consistent explanation of what was checked, what remains uncertain, and why a case was escalated.

### Persona 3: Customer Support Agent

- **Role:** A support agent who responds to customers whose identity verification is pending, unsuccessful, or requires more information.
- **Technical context:** Uses a CRM or support inbox alongside the verification dashboard. They may understand customer-service workflows but usually cannot interpret raw provider payloads or make compliance decisions.
- **Pain point:** Provider error messages are often technical or vague. The agent needs to explain the issue in clear, respectful language without promising approval or exposing sensitive internal checks.

## Jobs-to-Be-Done (JTBD)

### Persona 1: Identity Verification Operations Analyst

**JTBD:** When an identity-verification request returns a failed, conflicting, or unclear result, I want to understand the likely cause and see the relevant evidence in one place, so I can resolve the case accurately or send it to the right reviewer without repeatedly switching tools.

**Why AI is essential:** The evidence is not always presented in a consistent structure. Provider messages may be different across integrations, customer details may contain spelling or formatting variations, and supporting documents may contain unstructured text. A fixed lookup table can explain known error codes, but it cannot reliably interpret an unfamiliar provider message together with case notes and extracted document details. AI can synthesise these different inputs, identify possible explanations, distinguish evidence from assumptions, and return a structured investigation summary. Deterministic checks still handle exact comparisons and policy rules; AI handles the interpretation between them.

### Persona 2: Compliance or Risk Team Lead

**JTBD:** When an analyst escalates a complex verification case, I want a concise, evidence-linked summary of the mismatch, prior checks, and unresolved questions, so I can make a faster and more consistent review decision.

**Why AI is essential:** Escalated cases can contain long notes, several provider responses, and different kinds of supporting evidence. A template can enforce which fields are recorded, but it cannot meaningfully summarise varied case histories or explain how pieces of evidence relate. AI can create a readable, structured case brief and point to the source items behind each observation. It must not approve or reject a customer on its own; the authorised reviewer remains responsible for the decision.

### Persona 3: Customer Support Agent

**JTBD:** When a customer asks why their identity verification has not succeeded, I want to turn the verified case findings into a clear and appropriate response, so I can explain the next step without giving misleading information or exposing internal risk details.

**Why AI is essential:** The explanation must adapt to the actual case, the customer's question, and the information that is safe to disclose. Prewritten templates work for common situations, but they become repetitive or inaccurate when several issues occur together or the customer's question is phrased unexpectedly. AI can generate a context-specific response grounded only in approved case findings and support guidance. A deterministic privacy and disclosure layer must still prevent restricted information from being shown.

## Core AI Use Cases

### 1. Natural-Language Case Investigation

- **Triggering user action:** An analyst opens a case and selects **Investigate with AI**, or asks a question such as, "Why might this verification have failed?"
- **AI capability:** Retrieval-augmented generation (RAG) combined with structured output. The system retrieves the case's provider responses, customer-submitted information, internal notes, and relevant approved guidance, then produces a structured investigation.
- **Expected output / UI change:** An investigation panel showing:
  - A plain-language summary of the issue.
  - Observed mismatches or missing information.
  - Possible explanations, clearly labelled as hypotheses.
  - Evidence references supporting each observation.
  - Questions or checks an analyst should complete next.
- **Why not deterministic?** A lookup table can map known provider error codes to fixed descriptions, but it cannot provide equivalent quality when the same case contains a combination of unfamiliar messages, inconsistent text, and free-form notes. The AI's value is its ability to interpret and synthesise context across variable inputs. Exact field comparisons and known error-code mappings remain deterministic checks.

### 2. Document and Data Mismatch Explanation

- **Triggering user action:** An analyst uploads or selects a sample identity document or supporting document and asks the system to compare it with the identity details already entered in the case.
- **AI capability:** Document text extraction/OCR followed by multimodal or text-based reasoning and structured comparison output. For an initial course implementation, OCR output can be mocked or supplied as text, avoiding dependence on a live identity-provider integration.
- **Expected output / UI change:** A comparison view that lists fields such as name, date of birth, and document number; highlights differences; classifies them as exact match, formatting variation, mismatch, or not available; and explains the uncertainty. The analyst can inspect the original extracted text alongside the comparison.
- **Why not deterministic?** Exact comparisons are deterministic and should remain so. However, real-world text can contain OCR mistakes, reordered names, abbreviations, spacing differences, and inconsistent date formats. A rule-based normaliser handles known variations but struggles to interpret less predictable combinations. AI can explain likely semantic or formatting differences and flag uncertain extraction, while deterministic validation enforces exact requirements and prevents the model from silently changing identity data.

### 3. Evidence-Grounded Escalation Summary

- **Triggering user action:** An analyst selects **Prepare escalation** on a case that requires a senior or compliance review.
- **AI capability:** RAG and structured generation.
- **Expected output / UI change:** A draft escalation brief containing the case background, checks already completed, evidence found, unresolved issues, and the reason human review is needed. Each factual statement should link back to a case item or source. The analyst can edit the draft before submitting it.
- **Why not deterministic?** A fixed form can collect standard fields, but it cannot create an equally useful synthesis from case histories that differ in length, wording, and evidence type. AI can condense variable information while preserving the relationships between findings. The system should label missing evidence rather than invent it, and a human must approve the escalation.

### 4. Customer-Safe Response Drafting

- **Triggering user action:** A support agent selects **Draft customer response** and chooses the customer's question or enters a short description of the enquiry.
- **AI capability:** Context-grounded conversational generation using approved support guidance and customer-safe case findings.
- **Expected output / UI change:** An editable response explaining the current verification status, any information the customer needs to provide, and the next expected step. The interface also shows which case facts and guidance were used to create the draft.
- **Why not deterministic?** Templates can cover routine cases, but they cannot respond naturally to varied customer questions while adapting to the exact combination of issues in a case. AI can interpret the question and compose a relevant explanation. A deterministic disclosure filter and approved response rules must restrict sensitive details; the agent reviews and sends the message.

### 5. Conversational Case and Policy Assistant

- **Triggering user action:** An analyst or team lead asks a question in a case-side assistant, such as, "What information is still missing?" or "What does our review guide say about this type of mismatch?"
- **AI capability:** Retrieval-augmented conversational question answering, with optional tool calling to retrieve permitted case fields.
- **Expected output / UI change:** A concise answer grounded in the selected case and approved internal review guidance, with links to the source case fields or policy passages. If the available information is insufficient, the assistant says what is missing instead of guessing.
- **Why not deterministic?** A menu of fixed questions or a decision tree only supports questions anticipated by its designers. Analysts ask questions in different wording and combine case-specific and policy-related context. AI can interpret these natural-language questions and retrieve and synthesise relevant passages. Access control, policy rules, and any final case decision remain deterministic and human-governed.

## Initial Scope and Safety Boundaries

The first course version will use a small, controlled dataset of fictional verification cases, mocked provider responses, sample document text, and a short set of approved review-guide documents. This makes the product buildable without access to live NIN/BVN systems or real customer records.

The product is an **analyst-assistance tool**, not an automated identity-verification authority:

- It will not independently approve, reject, or block a person's identity.
- It will not invent missing identity details or treat a hypothesis as a verified fact.
- It will show evidence references and communicate uncertainty.
- Sensitive fields will be masked in customer-facing drafts unless explicitly approved for disclosure.
- Human analysts and authorised reviewers retain responsibility for decisions.
- Deterministic code will continue to enforce access control, required fields, exact validation rules, and audit logging.

## Why VerifyNow AI Is AI-Native

VerifyNow AI is built around interpreting unstructured, inconsistent, and context-dependent verification evidence. Without AI, it would be reduced to a conventional case dashboard with fixed error-code descriptions and static templates. Those deterministic features are still important, but they cannot deliver the product's central value: helping a human reviewer understand unfamiliar combinations of evidence, produce traceable case summaries, and communicate case-specific findings appropriately. The AI layer is therefore load-bearing, while deterministic controls and human review keep the workflow safe and accountable.
