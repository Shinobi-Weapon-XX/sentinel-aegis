# Sentinel Aegis 5.0
**A Singapore compliance investigation, from transaction monitoring to board oversight**  
Portfolio edition · Fictional data

Singapore-centric RegTech platform for regulatory intelligence, compliance surveillance, transaction mapping, risk assessment and governance oversight. Created by Adiputera Saadon.


![Sentinel Aegis and the Orchid SG transaction map](docs/overview.png)

## The decision
A Singapore company pays S$125,000 to a Dubai counterparty. Two days later, S$115,000 arrives from London. What can a compliance practitioner reasonably conclude, and what evidence should the board ask for?

## Try the exercise
**[Open the interactive demo](https://sentinel-aegis-sg.netlify.app/)**

For offline use, download this repository, extract it and open [site/index.html](site/index.html) in a browser. There are no dependencies, accounts or API keys. GitHub's source viewer shows the code.

1. Select **Isolate return path** to inspect three of the six transfers.
2. Open **Control review** and choose a response. Try closing on the route alone.
3. Open **Board brief** to see how the response changes the owner and next action. Print or save a PDF.

![Sample board brief with escalation](docs/brief.png)

## Design and limits
The browser renders an embedded SVG route map, a fixed ledger and three decision branches. The amber route is a predefined teaching example. Its S$359,000 total sums all three legs. It is neither a loss estimate nor proof that the funds are identical. The exercise uses no live regulatory feeds, background requests, saved responses or predictive model. Reloading starts a fresh session.

The professional prototype separately explores Singapore regulatory monitoring, entity mapping, investigation records and scenario analysis. Its implementation and data are excluded here.

[Architecture, checks and roadmap](docs/PROJECT.md) · [Rights](NOTICE.md)
