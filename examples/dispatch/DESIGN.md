# Dispatch desk

A fictional example for a regional delivery team.

## Task

At shift change a dispatcher needs to assign the next late stop without losing track of its route. A reassignment must remain reversible until the replacement driver confirms.

## Direction

Use the route sequence as the organizing detail. A compact stop number connects the queue, map and confirmation. The queue gets the widest column because the dispatcher compares delays before opening the map.

## Foundations

| Role | Choice | Reason |
| --- | --- | --- |
| Canvas and text | #F4F6F8 and #162435 | Calm reading surface |
| Action | #174BB5 with white text | Reserve for assignment |
| Delay | #852D12 on #FFF0E8 plus a clock and minutes | Urgency survives grayscale |
| Data | System sans, 16px/24px, tabular figures | Align minutes and stop numbers |
| Grouping | 8px within a stop, 24px between routes | Show ownership without extra boxes |

## Behavior

Sort by minutes late. Keep unknown ETAs in a separate group labelled “Awaiting location”. Never interpret a missing ETA as on time. When the list and map can no longer fit side by side, make the map a secondary view and preserve the selected stop.

“Assign to Noor” opens a confirmation naming the route and stop. A failed request keeps the selection and offers “Retry assignment”. Return focus to the affected stop. Maintain a visible pending label until acceptance.

Move the map marker only after the user selects a stop. With reduced motion, jump to the destination and retain the stop number.

## Evidence

Proposed design. Observe whether a dispatcher can distinguish a missing GPS signal from a delayed delivery before adopting the sorting rule.
