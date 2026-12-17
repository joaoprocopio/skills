# Issues

The issue tracker is this repo's GitHub Issues, used through `gh`.

## Write an issue

Title the goal in `GLOSSARY.md` terms. Open the body with the goal, then a done criterion that passes or fails.

## Triage labels

| Role                               | Label             |
| ---------------------------------- | ----------------- |
| The owner has not evaluated it     | `needs-triage`    |
| Waiting on the reporter            | `needs-info`      |
| Specified well enough for an agent | `ready-for-agent` |
| Needs a human                      | `ready-for-human` |
| Will not be done                   | `wontfix`         |

PRs as a request surface: no.

## Wayfinding operations

- Map: one issue labelled `wayfinder:map`.
- Ticket: a sub-issue of the map (`gh issue create --parent map_number`), labelled `wayfinder:type`.
- Blocking: `gh issue edit ticket_number --add-blocked-by blocker_number`. Read it with `--json blockedBy`.
- Frontier: the map's open sub-issues with no open blocker and no assignee, first in map order.
- Claim: `gh issue edit ticket_number --add-assignee @me`.
- Resolve: comment the answer, close the issue, and add a one-line pointer to the map's Decisions-so-far.
