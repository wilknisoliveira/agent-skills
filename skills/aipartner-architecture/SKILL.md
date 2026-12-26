---
name: "aipartner-architecture"
description: "Optionally deepen an aipartner feature discussion with a concise architecture proposal in chat once the business scope is defined."
argument-hint: "Optional: the feature, technical decisions to explore, or project resources to consult"
user-invocable: true
disable-model-invocation: true
---

## User Input

```text
$ARGUMENTS
```

Use the agreed business scope from the conversation and the user's input. Empty input means
review the feature currently under discussion.

## 1. Consult available project expertise

First, discover the skills and subagents available for the project. Load requested skills and
relevant project skills whose instructions have yet to be read. Reuse current instructions and
findings already in the conversation. If an available subagent can help resolve a technical
decision and the environment permits delegation, give it a focused, read-only question.
Continue with the available project context when no relevant specialist is available. Tell the
user if a resource they requested could not be loaded.

## 2. Continue the feature discussion

This command adds an optional technical review to the existing conversation. Continue the
discussion in the same chat using the question style from `/aipartner-talk`. When a gap affects
the design, explain its consequence and ask focused questions, usually one or two. Discuss the
affected part with the user before treating a choice as settled. If the business scope is still
forming, use the conversation to clarify it before proposing the affected architecture.

Read root `AGENTS.md` and `CLAUDE.md` when present, their required reading, and the project
guidance, code, and configuration relevant to the feature. Ground the proposal in the current
architecture and explain what the feature can reuse. Give a short reason for each proposed
addition that introduces a dependency or changes an established convention.

## 3. Present the architecture in chat

Use the user's language. Open with the recommended design and the decisions that shape it.
Cover only the areas that matter to the feature:

- Component relationships and data flow, with a small diagram when it helps.
- Screen flows and meaningful transitions.
- Backend entities, model relationships, and controller or API responsibilities.
- External systems, why the feature uses them, and how failures affect the flow.
- CI/CD or deployment changes and their expected impact.
- Proposed technologies, libraries, or frameworks and their role.
- Permissions, data migration, or compatibility when they influence the design.

Compare alternatives only when a trade-off changes the decision. Close with a short summary of
confirmed decisions, assumptions, and open questions for the ongoing conversation. Once the
design is settled, those decisions can inform `/aipartner-spec` if the user invokes it.

Keep the review concise and read-only. Present it only in chat. Leave code examples, suggestions
to write code, and implementation tasks out of the review. This command grants no permission to
implement the feature, create planning artifacts, edit project files, or start the spec.
