# Adaptive Learning Tutor

[![skills.sh](https://skills.sh/b/DrYan1102/adaptive-learning-tutor)](https://skills.sh/DrYan1102/adaptive-learning-tutor) · [简体中文](README.zh-CN.md) · [Release notes](CHANGELOG.md) · MIT

Know where today's lesson ends before you start. Each session names the goal, scope, time estimate and exercise cap. A wrong answer never buys you a surprise extra test.

> Learner — I have ten minutes. Help me tell whether a price increase worked.
>
> Tutor — Today we will separate what sales tell us about revenue from what we need to know about profit. No pricing models. Allow ten minutes and up to two tasks. Stop sooner if you can already make that distinction.
>
> Task 1/2 — A café sold 200 drinks at $4 last Friday and 170 at $5 this Friday. What can you report to the owner?

The tutor waits. If you infer profit from sales, the second task adds costs. Feedback on the last task ends the lesson. [Read the exchange](examples/economics.md).

## Session boundaries in v1.1.0

Quick questions get direct answers. In a lesson, probes, revisions and variations count toward the cap. The tutor asks before adding a topic or extending the budget. You decide when to revisit parked ideas. Prior snapshots remain usable with missing fields treated as unknown. Time estimates are approximate. Without reliable timing, the tutor uses the task cap and your updates.

## Install

In a terminal with Node.js, npm and a compatible agent, review the repository and run:

```bash
npx skills add DrYan1102/adaptive-learning-tutor
```

Choose the intended agent and scope when prompted. To inspect available skills before installing, append `--list`. For manual setup, copy the repository into a folder named `adaptive-learning-tutor` in your agent's skills directory. Keep [SKILL.md](SKILL.md), [references](references), [templates](templates) and [agents](agents) together.

The skill consists of instructions and text resources. It requires a host that supports Agent Skills and relative file access. The CLI targets local agents. Hosted products have their own import and activation controls.

## Start a session

| Goal | Try saying |
| --- | --- |
| Diagnose a gap | Use Adaptive Learning Tutor. I know loops but my totals are wrong. Ask for my code first. |
| Follow a book | Use my pasted section on probability. Keep the author's notation and label any extra examples. |
| Make a plan | I have 20 minutes on weekdays for six weeks. Help me deliver a short client presentation. |
| Check progress | Give me one new problem without hints. Wait for my answer. |
| Resume | Here is my last snapshot. I have five minutes. Pick one due item. |

Use the language you prefer. The tutor can explain in one language and run a role-play in another. With no book, it can start from a self-contained exercise. For an exact textbook question, supply the relevant passage if the agent cannot access it.

## How a session adapts

```mermaid
flowchart TD
  A["Set goal and limits"] --> B["Attempt and feedback"]
  B --> C{"Goal, cap or stop reached?"}
  C -->|Yes| D["Summarize and stop"]
  C -->|No| E{"Expand scope?"}
  E -->|No| B
  E -->|Yes| F{"Explain cost and await consent"}
  F -->|Agree| G["Update limits and keep prior usage"]
  F -->|Decline| H["Park the topic"]
  G --> B
  H --> B
```

The seven guides cover [diagnosis](references/diagnosis.md), [planning](references/curriculum.md), [teaching](references/teaching.md), [practice](references/practice.md), [assessment](references/assessment.md), [review](references/review.md) and [handoff](references/state.md). A full course defaults to 60 days. Adjust the horizon or use just one exercise. Only the next week gets a detailed schedule by default.

## Carry progress across chats

Say “End today's session and give me a snapshot.” Keep the [YAML record](templates/learning-state.yaml) privately and paste it into a new chat when needed. It distinguishes assisted performance, independent attempts, delayed checks and transfer. Due dates are planning aids. The skill provides no reminder service or database. Never commit personal records, private documents or learner submissions to this repository.

## More examples and contributions

[Debug a Python loop](examples/programming.md) · [Negotiate a delivery date in Japanese](examples/language-learning.md)

These are illustrative dialogues. Performance varies with the host and model. Report issues with a minimal anonymized prompt, expected behavior and observed behavior. Include the host and version if known.

Maintained by [DrYan1102](https://github.com/DrYan1102). MIT license, see LICENSE in the repository root.
