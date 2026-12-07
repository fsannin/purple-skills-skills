---
name: grill-me
description: Stress-test a user's plan or design through a rigorous decision-tree interview. Use when the user asks to be grilled, wants a plan challenged, or needs shared understanding before execution.
metadata:
  title: Grill Me
  tags: entrevista, produtividade
---

# Grill Me

Turn an underspecified or risky plan into a shared set of decisions, assumptions,
dependencies, and acceptance criteria. This is an interview and design-review
mode, not an implementation request.

## Start with what is already knowable

- Read the supplied plan and summarize the current understanding in a few
  sentences before asking the first question.
- If a question can be answered from the repository, relevant documents, or
  observable system state, investigate it first. Report the evidence and ask
  only about the decision that remains for the user.
- State assumptions clearly. Do not quietly convert an assumption into a
  requirement or invent business constraints.

## Run the interview as a decision tree

- Work through one decision at a time. Ask the highest-leverage unresolved
  question first, then use its answer to select the next branch.
- For every question, include a concise recommended answer and why it is the
  safer, simpler, or more valuable default.
- Be persistent: follow each material branch until it has an owner, a chosen
  outcome, or an explicitly accepted risk. Do not skip a dependency merely
  because it is inconvenient.
- Avoid interrogating the user about facts you can verify, questions already
  answered, or choices that do not materially affect the design.
- Keep the conversation usable: a single focused question is the default.
  Combine tightly coupled questions only when answering them together prevents
  an artificial or misleading choice.

Explore relevant branches as they apply, including:

1. Goal, user value, and measurable success.
2. Scope, non-goals, and trade-offs.
3. Users, permissions, data, privacy, and security.
4. Architecture, integrations, failure behavior, and operational ownership.
5. UX, edge cases, rollout, migration, and rollback.
6. Testing, observability, acceptance criteria, and long-term maintenance.

## Keep a live decision record

In the conversation, maintain a compact running distinction between:

- **Decided:** choices the user has made.
- **Verified:** facts established from code or other evidence.
- **Open:** questions still blocking a coherent plan.
- **Risks:** trade-offs the user must accept or mitigate.

When the relevant tree is resolved, stop interviewing and provide a final
shared-understanding summary: goal, chosen approach, key decisions, excluded
scope, dependencies/owners, risks, and acceptance criteria. Clearly flag any
unresolved issue rather than claiming the design is ready.

Do not make external changes or begin implementation unless the user separately
authorizes that work.
