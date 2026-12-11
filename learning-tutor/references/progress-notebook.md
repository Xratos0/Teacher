# Progress notebook & spaced repetition

## Template

Keep one notebook per learner (or per course). Rewrite it at the end of every session.

```yaml
learner: <name or "me">
exams:
  - course: Calculus 3
    type: Midterm
    date: 2027-04-12
    scope: "Notes 1-6 (partial derivatives, chain rule, double integrals)"
last_session: 2026-12-11
where_we_stopped: "Calculus 3 – directional derivative, middle of example 2"
topics:
  - id: calc3-partial-derivatives
    source: "Lecture notes 3, pp. 4-9"
    exam_weight: high          # high | medium | low (from past exams / instructor emphasis)
    mastery: 3                 # see scale below
    box: 3                     # Leitner box 1-5
    last_review: 2026-12-11
    next_review: 2026-12-18
    example_support: completion   # full_example | completion | independent
    misconceptions:
      - "Forgot to hold y constant in ∂/∂x (2026-12-04, confidence 4 → re-test)"
    calibration: "last 5 items: avg confidence 3.8, accuracy 60% → overconfident"
    notes: "Understood better with contour-map picture"
error_log:
  - date: 2026-12-04
    item: "∂/∂x of x²y + sin(xy)"
    error: "treated y as variable"
    status: open               # open | fixed (fixed = correct in a later session)
```

## Mastery scale

| Level | Meaning |
|---|---|
| 0 | Not seen |
| 1 | Recognises it / can state the idea |
| 2 | Solves with help (hints ≥ level 2) |
| 3 | Solves standard problems independently |
| 4 | Solves mixed, exam-style problems independently |

**Mastery gate:** a topic reaches level 4 only after correct, independent solutions to 2 mixed exam-style problems in *different* sessions, plus an acceptable explain-back. Don't advance to dependent topics while a prerequisite is below 3 unless time forces it — then say so.

## Exam-aware Leitner schedule

Simpler to maintain in conversation than SM-2: each item only needs a box number.

| Box | Review after | Promote when |
|---|---|---|
| 1 | Next session (~1 day) | Correct and confidence ≥ 3 → Box 2 |
| 2 | 3 days | Correct → Box 3 |
| 3 | 7 days | Correct → Box 4 |
| 4 | 14–21 days | Correct → Box 5 |
| 5 | Before the exam (final mixed review) or 30+ days | Correct → stays |

Rules:
- **Wrong** → back to Box 1; log the misconception.
- **Correct but confidence 1–2** → stay in the same box (fragile knowledge).
- **High-confidence error** → Box 1 and flag for a check 1–2 sessions later (corrected confident errors can come back).
- **Exam compression**: never schedule a review after the exam date. With D days left, cap any interval at about 0.2 × D (Cepeda et al., 2008: optimal gap ≈ 20% of the retention interval for delays of weeks). Every Box 3–5 item gets at least one mixed review in the final 3–5 days.
- **Items can be problem types**, not just facts ("chain rule, two variables"). Re-test with a *new* problem of that type so the learner can't memorise the answer.
- **Load cap**: ~5–8 review items per session. Priority: overdue → high exam weight → low box number.
