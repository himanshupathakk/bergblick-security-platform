# Bergblick – E-Commerce Security Assessment with a Live SOC Dashboard

A running online shop with a **live Security Operations Center (SOC) dashboard** beside it.
Attacks are launched from the SOC, fire **real HTTP requests** at the shop's own endpoints, and are
detected from the resulting traffic. Every detection is mapped to a risk (R-xx) and a security control
(C-xx) from the security assessment. Switching a control off really changes the outcome.

Team project in the course **IT Security**, M.Sc. Applied Computer Science, SRH University (2026).
Bergblick is a fictional mountaineering-gear retailer used as a case study.

![SOC dashboard](docs/screenshots/1-soc-dashboard.png)

## What it shows

- **Live SOC dashboard:** security posture gauge, alerts by severity, live request log, attack launcher,
  switchable security controls and detection quality (true positives, false positives, false negatives,
  precision and recall)
- **Security assessment pages:** risk register, STRIDE threat model, security architecture,
  incident-response workflow, security testing, executive report, audit log and timeline
- **Role-based access control:** customer, admin and SOC analyst roles; SOC pages require the SOC role
- **Real logic, not an animation:** passwords are hashed with Werkzeug, attacks are real `requests.post`
  calls with rotating IPs, and detectors are threshold and ratio rules over the real event stream

## Attack scenarios

| Scenario | Risk | Control that stops or detects it |
|---|---|---|
| Credential stuffing (40 breached logins) | R-02 | C-01 bot management, C-18 aggregate monitoring |
| E-skimming (malicious script on the payment page) | R-01 | C-13 tag-manager governance, C-11 CSP + SRI, C-12 tamper detection |
| Conditional skimmer (fires ~1 in 200 sessions) | R-01 | Shows a realistic **false negative** of tamper detection |
| Genuine €1,800 order | – | Shows a realistic **false positive** of fraud scoring (held for review, not rejected) |
| Crude card testing (one session, many tries) | R-05 | C-15 velocity limits |
| Distributed card testing (one try per session) | R-05 | Only C-18 aggregate monitoring catches it |
| Invoice fraud (stolen identity) | R-06 | Fraud scoring |
| Phished admin login | R-03 | C-04 staff MFA |

![Risk register](docs/screenshots/4-risk-register.png)
![STRIDE threat model](docs/screenshots/5-stride-threat-model.png)

## Run it

```bash
pip install -r requirements.txt     # Flask + requests
python run.py
```

- Shop: http://127.0.0.1:5001/
- SOC dashboard: http://127.0.0.1:5001/soc

Demo accounts (fictional, local only):

| Role | E-mail | Password |
|---|---|---|
| Customer | `lena@example.de` | `customer123` |
| Admin | `admin@bergblick.de` | `admin123` |
| SOC analyst | `soc@bergblick.de` | `soc123` |

Open the shop and the SOC side by side: every click in the shop and every launched attack appears in
the live request log.

## Verify the logic

```bash
python verify.py
```

Runs nine scenarios through the real request handlers (edge blocking, skimmer exposure, both
false-negative cases, the false positive, the true positive, MFA, distributed card testing and clean
browsing with zero alerts) and prints the result of each.

![Security testing](docs/screenshots/6-security-testing.png)

## Project structure

```
run.py                  start the server (port 5001)
app/__init__.py         Flask app: shop routes, SOC API, security pages
app/monitor.py          event bus and live detectors mapped to R-xx / C-xx
app/attacker.py         sends real HTTP attack traffic to the shop
app/data.py             products, breach corpus, controls
app/users.py            demo users and roles (hashed passwords)
app/security.py         role-based access decorators
app/audit.py            audit logging
app/templates/          shop, checkout, SOC and security-assessment pages
verify.py               nine-scenario logic check via the Flask test client
```

## Security concepts covered

CIA triad · AAA (authentication, authorization, accounting) · STRIDE threat modeling · qualitative risk
analysis and risk register · defence in depth · PCI DSS context · security monitoring and detection
engineering · false positives / false negatives · incident response

## Scope

Runs locally as a controlled, repeatable demo. The attacker runs on the same machine, and order volumes
and the breach corpus are illustrative. Possible next steps: persist events to a database and run the
attacker from a second machine.

## Tech stack

Python · Flask · Werkzeug · requests · HTML / CSS / JavaScript · Jinja2
