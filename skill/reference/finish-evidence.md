# Evidence for corrections

Use this with [new-work.md](new-work.md) after a `fix`, `rebuild`, or `recapture` verdict. Keep the reviewed direction and required checks as the basis for the next decision.

## Before a batch

- Honor the user's time or correction limit if they supplied one. Count a fix batch or rebuild as one correction. A recapture repairs evidence and still uses the time budget. The parent workflow's unattended and no-progress limits also apply. Leave time to capture and review the result. If the limit is reached, report the latest supported disposition and the remaining or unverified checks.
- Before editing, copy the reviewed screenshots needed for the findings into a new batch folder under `.impeccable/review/before/`. Keep the filenames and pass the exact paths for this batch. For `recapture`, follow the parent capture path without changing the build.
- Tie the batch to the findings and the reviewer's `keep` item. Contradictory user captures still trigger a full review.

## After a batch

- Recapture the same route, viewport, scroll position and UI state using the existing capture path. Match motion preference and any selected theme. When the defect concerns a specific state or region, point to that state or a matched crop. Keep the required full captures for the review.
- In the existing handoff, name each material finding, its expected visible change, and the before and after paths. Include objective checks separately. A fix gets a verdict pass; a rebuild gets a fresh full review. Use the reviewer output to decide whether the material gap closed and the `keep` item survived.
- If before evidence was lost or conditions changed, identify that gap. A current capture can prove an observable requirement on its own. Any comparison that depends on missing evidence stays unverified. An invalid current capture follows the normal recapture path.

For work that spans sessions, save the current packet and verdict with the captures as project working material. Resume from the last reviewed evidence and open findings.
