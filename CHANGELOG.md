# Release notes

## v1.1.0 — Goal-Driven Learning & Learner Autonomy

- Start each lesson with an outcome, exclusions, time estimate, exercise cap and exit criteria. Standalone questions stay short.
- Ask before expanding a lesson. Store optional topics separately from reviews.
- Count diagnostic tasks, retries and transfer exercises. Stop on success, budget exhaustion or learner request.
- Record help, independence, delayed recall and transfer separately. Distinguish mechanistic claims from measured effects.
- Resume paused sessions without resetting the cap. Snapshot schema 2 accepts older records with unknown fields. No migration required.

To try it, ask for a five-minute review with one question. After the answer, expect feedback and a conclusion even if the answer was incomplete.

## v1.0.0 · Adaptive Learning Tutor

First public edition of a multilingual tutoring skill for agents that can read SKILL.md and its references.

- Start with a representative task or learn from an assigned textbook.
- Build a flexible study plan with a detailed first week.
- Switch between explanation, coached practice and independent assessment.
- Carry evidence, unresolved errors and due reviews between sessions using a portable YAML record.
- Explore sample lessons in economics, Python and business Japanese.

Install with `npx skills add DrYan1102/adaptive-learning-tutor` in a compatible environment. See the [English guide](README.md) or [中文指南](README.zh-CN.md).

The skill includes no background scheduler, learner database or automatic cross-chat storage. Keep personal records outside the public repository.
