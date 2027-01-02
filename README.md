# Sentinel Aegis 6.0
**A Singapore compliance investigation, from transaction monitoring to board oversight**  
Portfolio edition · Fictional data

Singapore-centric RegTech platform for regulatory intelligence, compliance surveillance, transaction mapping, risk assessment and governance oversight. Created by Adiputera Saadon.


![Sentinel Aegis and the Orchid SG transaction map](docs/overview.png)

## Regulatory desk
Choose **Start guided tour**, then switch among eight Singapore institution profiles. Explore fictional MAS and PDPC scenarios. Simulate a failure twice, restore the feed and confirm the sample comparison. Select **Impact** to test a control mapping and change scope, coverage, business impact, deadline or owner. Save a review, escalate it, simulate remediation and verify the sample evidence. **Board report** prepares a printable brief for the selected institution.

The exercise adds half the gap score to five times impact and deadline points (0–25). High starts at 50 and Urgent at 75. These are illustrative weights. The notices do not describe actual regulatory requirements. Each profile has separate temporary state. No registration, credentials, private records or outbound alerts are involved.

## The decision
A Singapore company pays S$125,000 to a Dubai counterparty. Two days later, S$115,000 arrives from London. What can a compliance practitioner reasonably conclude, and what evidence should the board ask for?

## Try the exercise
**[Open the interactive demo](https://sentinel-aegis-sg.netlify.app/)**

For offline use, download this repository, extract it and open [site/index.html](site/index.html) in a browser. There are no dependencies, accounts or API keys. GitHub's source viewer shows the code.

1. Select **Isolate return path** to inspect three of the six transfers.
2. Open **Control review** in scenario A. Inspect all three files, choose **Recommend closure** and open **Board brief**. The case remains open.
3. Select **Compare scenario B**. Review the cancellation, agency mandate and fee reconciliation. Recommend closure again. The case awaits independent sign-off.
4. Print the brief or save it as a PDF. Switching scenarios resets the evidence checklist and analyst choice.

![Sample documented refund awaiting review](docs/brief.png)

## Design and limits
The browser renders an embedded SVG route map, a fixed ledger and two alternative sets of evidence. The amber route is a predefined teaching example. Its S$359,000 total sums all three legs. It is neither a loss estimate nor proof that the funds are identical. The exercise uses no live regulatory feeds, background requests, saved responses or predictive model. Reloading starts a fresh session.

The professional prototype separately explores Singapore regulatory monitoring, entity mapping, investigation records and scenario analysis. Its implementation and data are excluded here.

[Architecture, checks and roadmap](docs/PROJECT.md) · [Rights](NOTICE.md)
