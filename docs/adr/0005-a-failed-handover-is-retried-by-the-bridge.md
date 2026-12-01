# 0005: A failed handover is kept and retried by the bridge

- Status: accepted
- Date: 2026-11-20 (from the design, written down 2026-12-01)

## Context and Problem Statement

noticebox posts a decision once and doesn't repeat it. Invoice Ninja or noticebox may be down at that moment, and a handover can fail
halfway. No accepted request may get lost, and none may become two quotes.

## Decision Outcome

The bridge keeps the failure and tries again by itself. The webhook answers 200 as soon as the decision is recorded (500 only when it can't be), and the handover runs after it. One
row per submission holds what each step made, stored before the next step starts, so a second post or a retry never makes a second
client, quote or document. A failure is tried again after 1, 2, 4 … 60 minutes for 24 hours, with one push (ntfy) when it first fails
and one when it is given up.

### Consequences

- Good: an outage of either side needs nobody, and a half-done handover goes on where it stopped.
- Bad: a 200 says only that the decision was recorded. A handover given up after 24 hours is done by hand.
