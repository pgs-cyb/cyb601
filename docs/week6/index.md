# Week 6 – Observability and detection engineering

Week 6 has students send logs, metrics and traces from every layer to the class stack, add runtime detection, and measure how well their detections work. CLO 6.

## Slides of Week 6
[Week 6 slides](./CYB601-Week6.pdf)


## Assignments

Week 6 has three pieces of work: the discussion, the Google Skills lab and Lab 6. All are due by Sunday at 11:59 p.m. Pacific, except the primary discussion post, due Thursday.

### Discussion (20 pts)

**Prompt.** In the 2013 Target breach the malware alerts fired and nobody acted; in 2020 FireEye found the SolarWinds intrusion from a single unusual device registration. Using both cases, argue whether the harder engineering problem is collecting telemetry or acting on it. Propose two metrics a security lead should report monthly to show detection is improving.

**What a full-marks post does**

- Uses specifics from both incidents, not a general claim about alert fatigue.
- Takes a clear position on collection versus response, with reasons tied to the cases.
- Proposes two concrete, measurable metrics and says what each would show.
- Cites at least one primary source beyond Anderson, in APA 7, in at least 200 words.
- Replies to two classmates (50 words or more each), engaging with their metrics.

### Google Skills lab (20 pts)

*Logging and Monitoring in Google Cloud.* Upload the badge or summary screen showing your name, plus 3–5 sentences: which of your five Lab 6 detections could be built with Cloud Logging and log-based alerts, and which need something more? Which assurance metrics would you report?

### Lab 6 submission (40 pts)

- Push your work and the tag `lab6-submit`.
- Upload a 2-page lab report PDF: the detection coverage table (threat, ATT&CK technique, rule, fired or missed, time to alert, false positives); the one detection that uses a metric or trace; and your triage runbook for the noisiest alert.
- Grading uses the engineering lab rubric.

## Hands-on Lab 6: Telemetry, runtime detection and ATT&CK-mapped rules (40 pts, about 5 h)

You send logs, metrics and traces from every layer to the class observability stack, add runtime detection with Falco, write five detections tied to your threat model, then replay attacks and measure how well they fire.

**Before you start:** your cluster from Lab 1–5; your Grafana organization and tenant credentials for the class stack; the Lab 6 starter additions (the Alloy and Falco manifests); `sigma` with the pySigma Loki backend installed (`pip install sigma-cli pysigma-backend-loki`).

The pipeline you build:

![Lab 6 telemetry collection pipeline](./lab6_telemetry_collection_pipeline.png)

### Part A – Ship logs (about 45 min)

Deploy Grafana Alloy from the starter manifests and configure it to send five sources to your Loki tenant: application logs, Traefik access logs, ModSecurity audit logs, Keycloak authentication events and the k3s audit log from Lab 4. Confirm each stream appears in Grafana, and save a screenshot to `lab6/logs-arriving.png`.

### Part B – Metrics and traces (about 45 min)

Enable Alloy's Beyla component for the shop and the API. Beyla uses eBPF to produce RED metrics and traces with no code change; it needs the elevated privileges noted in the starter manifests. Send metrics to Prometheus and traces to Tempo. Then, in Grafana, follow one admin API request from its trace to its log lines, and save `lab6/trace-to-log.png`.

### Part C – Runtime detection with Falco (about 45 min)

Deploy Falco with its modern eBPF probe. Enable or write rules for four behaviors and trigger each:

| Behavior | How to trigger |
| --- | --- |
| A shell spawned in a container | `kubectl exec` into a pod and run `sh` |
| An unexpected outbound connection | curl an external address from a pod that should not |
| A write below a read-only path | touch a file in a read-only mount |
| A read of a service-account token | cat the projected token inside a pod |

Save the firing alerts to `lab6/falco-alerts.log`.

### Part D – Five detections, mapped to ATT&CK (about 60 min)

Pick five threats from your Lab 2 register. Write each as a Sigma rule tagged with its ATT&CK technique, in `lab6/sigma/`. Convert each to LogQL in ruler form and load it as an alert in your tenant:

```bash
sigma convert -t loki -f ruler -O add_line_filters lab6/sigma/ > lab6/rules/loki-rules.yaml
```

At least one detection must use a metric or trace signal, not just logs (for example, a spike in 401s, or an admin trace from a new client). Suggested set: credential stuffing, SQL injection attempts, admin access from a new client, token tampering, bulk data download.

### Part E – Replay and measure (about 30 min)

Replay your Lab 3 and Lab 5 attacks, plus 10 minutes of normal traffic. For each rule, record whether it fired, the time to alert and any false positives, in `lab6/coverage.md`:

| Threat | ATT&CK technique | Rule | Fired? | Time to alert | False positives |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

### Part F – Dashboard and runbook (about 30 min)

Build one Grafana dashboard with four panels an on-call engineer would need (for example: 401 rate, WAF blocks, Falco alerts, request latency). Export it to `lab6/dashboard.json`. Then write `lab6/runbook.md`: a half-page triage runbook for your noisiest alert, covering confirm, contain and escalate.

```bash
git add lab6/
git commit -m "Lab 6: telemetry, Falco, Sigma detections, dashboard, runbook"
git push
git tag lab6-submit
git push origin lab6-submit
```

### Deliverables checklist

- `lab6/logs-arriving.png` and `trace-to-log.png`
- `lab6/falco-alerts.log` with all four behaviors firing
- `lab6/sigma/` rules and `lab6/rules/loki-rules.yaml`, at least one using a metric or trace
- `lab6/coverage.md` with fired-or-missed, time to alert and false positives
- `lab6/dashboard.json` and `lab6/runbook.md`
- Tag `lab6-submit` pushed and report uploaded

### Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| No logs in Grafana | Wrong tenant or push URL in Alloy | Check the Loki endpoint and tenant header against your credentials |
| Beyla produces nothing | Missing privileges or wrong port | Grant the capabilities in the starter manifest; set the app's port |
| Falco pod crashes | eBPF probe not building on the kernel | Use the modern eBPF probe; confirm kernel headers if it falls back |
| `sigma convert` errors on a rule | Field names not matching your log labels | Add a pipeline or adjust the rule's field names to your Loki labels |
| A rule never fires on replay | Wrong label or threshold | Query the raw logs first, then fix the rule's selector |

## Instructor notes

The class observability stack carries every student's telemetry, so confirm multi-tenancy and per-student isolation before Week 6. Falco's eBPF probe and Beyla's privileges are the usual snags.

### Starter additions for Week 6

| Path | Contents |
| --- | --- |
| `app/observability/alloy.yaml` | Alloy config with the five log sources and the Beyla component, pointing at the class endpoints, with the tenant header left as a marked gap |
| `app/observability/falco.yaml` | Falco with the modern eBPF probe and the four example rules |
| `lab6/sigma/example.yml` | One worked Sigma rule, tagged with an ATT&CK technique, as a template |
| `lab6/README.md` | The Loki, Prometheus and Tempo endpoints and how to find each student's tenant and Grafana org |

### Class stack prerequisites

- Loki and Tempo in multi-tenant mode, one tenant per student; Prometheus accepting remote write with a per-student label; Grafana with one org per student. Verify a student cannot read another's data.
- 14-day retention is enough for the course and the capstone.

### Expected results

- All five log streams appear in the student's Grafana within minutes of applying Alloy.
- Beyla produces RED metrics and traces for the shop and API without any code change.
- All four Falco behaviors fire when triggered.
- On replay, most of the five detections fire; some miss, which is the teachable result. Grade the measurement and the analysis, not a perfect hit rate.

### Problems to expect

- Falco falling back from the modern eBPF probe on an unusual kernel: confirm the probe builds during the dry run; keep kernel headers available.
- Beyla producing nothing: usually missing capabilities or the wrong app port in the config.
- Students writing all five detections on logs only: enforce the metric-or-trace requirement, since the final plan's detection section leans on it.
- Tenant header left blank: the most common reason no data appears.