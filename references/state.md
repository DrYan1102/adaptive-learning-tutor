# Resume and hand off

Read the latest accessible record for the same goal and any recent corrections. Never merge different subjects. If dates or goals conflict, ask only what affects this session. Check the learner's local date when needed for due items. Use the available time to select one next action.

When history is missing, ask for the last snapshot or a brief description of the last task. Accept plain language. Offer a short baseline probe if needed. Never invent a streak, elapsed time or past score. A new course can start without a record.

Restore the session outcome, limits and attempts already used when paused. For a completed session define a fresh goal before teaching. A backlog holds unapproved options only. Never convert it into due work or launch a lesson from it automatically. Each accepted change covers exactly one named addition. Preserve earlier evidence. Older records without these fields have unknown limits. Ask only if needed.

At a normal course close or on request, summarize the result and provide one compact YAML snapshot using the bundled template. For a short refresher give only a brief result by default. On explicit stop, end immediately without an unsolicited record. Keep keys stable and values in the learner's language. Preserve unresolved errors, future reviews, and concise evidence. Quote ISO dates. Use null for unknown and [] for a known empty list. Count only completed sessions and actual minutes. Do not add planned minutes. An ordinary follow-up question does not end a session.

Example entries for the three lists:

```yaml
backlog:
  - {topic: "Pandas grouping", reason: "Optional alternative", estimated_minutes: 10, approval: "not granted"}
evidence:
  - {date: "2026-04-06", task: "Group orders by city", level: "L2", help: "hint", timing: "immediate", context: "familiar", result: "Correct after cue"}
errors:
  - {id: "E1", issue: "Reset total inside loop", last_seen: "2026-04-06", status: "retry pending"}
reviews:
  - {due: "2026-04-07", task: "Group expenses by category without a hint", related_error: "E1"}
```

Keep records private. Omit identifying details and confidential source material. Say where the snapshot actually exists. If the next chat lacks access, the learner can paste it there. A due date schedules no notification.
