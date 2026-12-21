# GridSync Energy — Asset-Threat-Vulnerability Risk Assessment

Each group member maintains only their own table below, labelled with their name
and assigned component. Agree ratings and treatments with the group, then update
your own table. The four tables together form the consolidated register. Link each
row to the relevant component mapping and evidence. Assess more than obvious
misconfigurations: consider trust boundaries, dependencies, misuse and
accidental-change scenarios, service availability, monitoring gaps, and
organizational risks such as unclear approval or insufficient awareness.

### Group member 1 — [Student name / component]

| Asset | Owner | Threat | Vulnerability | Risk Rating (L/M/H) | Treatment Strategy (Mitigate/Avoid/Transfer/Accept) | Proposed Mitigation | ISO/IEC 27001 Annex A | ISO/IEC 27017 |
|---|---|---|---|---|---|---|---|---|
| [EXAMPLE - REPLACE] GridSync web portal | Web tier owner | Unauthorised interception of portal traffic | Baseline serves the portal over HTTP without transport encryption | H | Mitigate | Terminate TLS at a controlled load balancer, redirect HTTP to HTTPS, and validate the deployed configuration | A.8.24 Use of cryptography; A.8.20 Network security | 12.4.1 (Cloud service monitoring); 13.1.1 (Network controls) |

### Group member 2 — [Student name / component]

| Asset | Owner | Threat | Vulnerability | Risk Rating (L/M/H) | Treatment Strategy (Mitigate/Avoid/Transfer/Accept) | Proposed Mitigation | ISO/IEC 27001 Annex A | ISO/IEC 27017 |
|---|---|---|---|---|---|---|---|---|
| To be completed | To be completed | To be assessed | To be assessed | To be assessed | To be decided | To be completed | To be identified | To be identified |

### Group member 3 — [Student name / component]

| Asset | Owner | Threat | Vulnerability | Risk Rating (L/M/H) | Treatment Strategy (Mitigate/Avoid/Transfer/Accept) | Proposed Mitigation | ISO/IEC 27001 Annex A | ISO/IEC 27017 |
|---|---|---|---|---|---|---|---|---|
| To be completed | To be completed | To be assessed | To be assessed | To be assessed | To be decided | To be completed | To be identified | To be identified |

### Group member 4 — [Student name / component]

| Asset | Owner | Threat | Vulnerability | Risk Rating (L/M/H) | Treatment Strategy (Mitigate/Avoid/Transfer/Accept) | Proposed Mitigation | ISO/IEC 27001 Annex A | ISO/IEC 27017 |
|---|---|---|---|---|---|---|---|---|
| To be completed | To be completed | To be assessed | To be assessed | To be assessed | To be decided | To be completed | To be identified | To be identified |

Include both technical and organizational risks. For example, assess unauthorized
access alongside weak access approval/review processes, and assess human error
alongside awareness and training gaps. The linked [Statement of Applicability](statement-of-applicability.md)
records control applicability and implementation; it does not replace this risk
register.

Use the L/M/H rating consistently and explain the reasoning in the vulnerability
and proposed-mitigation fields. Consider confidentiality, integrity, and
availability impacts, likelihood, affected dependencies, existing controls, and
residual risk after treatment. Connect proposed mitigations to tested configuration
and evidence; avoid listing an ISO control number without explaining why it applies.
