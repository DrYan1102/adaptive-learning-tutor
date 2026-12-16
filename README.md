# Adaptive Learning Tutor

[![skills.sh](https://skills.sh/b/DrYan1102/adaptive-learning-tutor)](https://skills.sh/DrYan1102/adaptive-learning-tutor) · [简体中文](README.zh-CN.md) · [Release notes](CHANGELOG.md) · MIT

Turn a goal into one small task. Try it, get feedback on the exact point of difficulty, then check what you can do on your own.

> “I have ten minutes. Teach me to tell whether a price increase worked. No textbook.”
>
> A café sold 200 drinks at $4 last Friday and 170 at $5 this Friday. What changed in revenue? What can you tell the owner about the decision?

The tutor waits for an attempt. If you infer profit from sales alone, it introduces cost data and asks you to revise your claim. A later task changes the setting to check whether the distinction carries over. [See the full exchange](examples/economics.md).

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
  A["Goal or saved record"] --> B["Try a small task"]
  B --> C{"What did the attempt show?"}
  C -->|Missing foundation| D["Study a worked example"]
  C -->|Partial success| E["Revise with one cue"]
  D --> B
  E --> B
  C -->|Independent success| F["Try a new setting"]
  F --> G["Record evidence and next review"]
```

The seven guides cover [diagnosis](references/diagnosis.md), [planning](references/curriculum.md), [teaching](references/teaching.md), [practice](references/practice.md), [assessment](references/assessment.md), [review](references/review.md) and [handoff](references/state.md). A full course defaults to 60 days. Adjust the horizon or use just one exercise. Only the next week gets a detailed schedule by default.

## Carry progress across chats

Say “End today's session and give me a snapshot.” Keep the [YAML record](templates/learning-state.yaml) privately and paste it into a new chat when needed. It distinguishes assisted performance, independent attempts, delayed checks and transfer. Due dates are planning aids. The skill provides no reminder service or database. Never commit personal records, private documents or learner submissions to this repository.

## More examples and contributions

[Debug a Python loop](examples/programming.md) · [Negotiate a delivery date in Japanese](examples/language-learning.md)

These are illustrative dialogues. Performance varies with the host and model. Report issues with a minimal anonymized prompt, expected behavior and observed behavior. Include the host and version if known.

Maintained by [DrYan1102](https://github.com/DrYan1102). MIT license, see LICENSE in the repository root.
