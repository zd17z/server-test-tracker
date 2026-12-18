# Server Test Tracker

I built a browser-based monitoring tool that detects server test failures, surfaces actionable alerts and tracks units through repair and retest.

> Source is private. This repository documents the engineering approach and results.

## The problem

Failed servers could sit unnoticed on factory test racks, holding up the test and product engineers who needed them.

## What I built

- **Live rack monitoring** with alert cards and desktop notifications on each refresh when a server's test state changes.
- **One-click next steps:** the related ticket and its status on each card, and a repair hand-off that prepares a repair request for technician confirmation.
- **Status that follows the unit** through repair and back into retest, so nobody has to chase it.
- **A technician-first UI:** compact panel, per-rack show/hide and notification controls, and a running estimate of when the next server will pass.
- **Automated static checks and behavioral testing against a simulated environment.**

## Results

- Test pass yield improved by approximately 25 percentage points during adoption
- Adopted across all three shifts
- Earned company-wide award recognition
- Built on my own initiative, owned end to end: design, development, deployment and maintenance

## Stack

JavaScript · Tampermonkey userscript · browser notifications · GitHub Actions
