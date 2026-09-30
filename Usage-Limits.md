# Usage Limits

Each App has its provider's usage limits. When a Stage's App hits one, the Ticket is **Limited**: nothing in its own work went wrong, it is held until the reset. The LIMITED box on the Shell names each App whose limit holds and when it resumes, for example `CLAUDE LIMITED until 3:45pm · resumes by itself`.

The limit holds every Stage on that App, whichever Ticket it belongs to. Stages on other Apps keep running.

## Short and long limits

- A reset less than a day away: the held Stages resume at the reset by themselves.
- A reset more than a day away: the run ends with every session saved. `/continue` resumes each where it stopped.

## The Review

A limit on the Review's App is put to you once, through a Question whose answer stands for every Ticket reaching the Review until the reset:

- **review with `<fallback>`**: run the Review on the "Review if limited" row set in `/config`, when there is one;
- **wait** for the reset;
- **open the PR unreviewed**: the Round's Review and Debate are skipped and the PR body opens by saying so, so a human review is required.

## The Debate

A limit on one Debate side settles the Findings without it: with TypeSafe on, each medium and low Finding is scored alone and fix at 0.5 or above; with TypeSafe off every such Finding is skip. A high Finding is fix either way. The Verdict's Notes say the side did not argue, so the PR lists it.

When the limited side runs on the Moderator's own App, the whole Debate waits for the reset and continues from where it was.

## Implement, Fix and Address

Held until the reset; no Question and no fallback.
