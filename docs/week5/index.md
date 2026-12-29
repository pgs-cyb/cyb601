# Week 5 – Network and application defense, Zero Trust

Week 5 has students put a WAF in front of the application and measure what it stops, then enforce Zero Trust inside the cluster with network policy and mesh identity. CLOs 2, 5 and 6.

## Slides of Week 5
[Week-5 Slide](CYB601-Week5.pdf)


## Assignments

Week 5 has three pieces of work: the discussion, the Google Skills lab and Lab 5. All are due by Sunday at 11:59 p.m. Pacific, except the primary discussion post, due Thursday.

### Discussion (20 pts)

**Prompt.** Critics say Zero Trust is a rebranding of least privilege and network segmentation. Using SP 800-207's tenets and one documented deployment, such as Google BeyondCorp or the U.S. federal strategy in OMB M-22-09, argue what is new and what is not. Then place a WAF, a NetworkPolicy and a mesh authorization policy in the 800-207 logical model, and say what each cannot see.

**What a full-marks post does**

- Takes a position on what Zero Trust genuinely adds, grounded in specific SP 800-207 tenets.
- Uses one documented deployment as evidence, with a link.
- Places all three controls in the 800-207 model and states a real blind spot for each.
- Cites at least one primary source beyond Anderson, in APA 7, in at least 200 words.
- Replies to two classmates (50 words or more each), engaging with their argument.

### Google Skills lab (20 pts)

*Securing Your Network with Cloud Armor.* Upload the badge or summary screen showing your name, plus 3–5 sentences: compare Cloud Armor's preconfigured rules and bot management with your ModSecurity deployment. What does the managed service give you, and what control do you lose?

### Lab 5 submission (40 pts)

- Push your work and the tag `lab5-submit`.
- Upload a 2-page lab report PDF: the blocked-versus-missed table across paranoia levels with false-positive counts; the one custom rule you wrote and why; the network-policy and mesh evidence; and the residual risks a WAF and a mesh cannot address.
- Grading uses the engineering lab rubric.

## Hands-on Lab 5: WAF, network policy and service-mesh mTLS (40 pts, about 5 h)

You attack the shop, put a WAF in front of it and tune it, then close the inside of the cluster with default-deny network policy and mesh mTLS so that only the right identity reaches each service.

**Before you start:** your cluster from Lab 1–4, now hardened; ZAP; the Lab 5 starter additions (the WAF Deployment and the Istio ambient values file). The three layers you build and what each stops:

![Lab 5 WAF, network policy and mesh defense layers](lab5_three_layer_defense_waf_networkpolicy_mesh.png)

### Part A – Baseline attack (about 30 min)

Run a ZAP active scan against the shop, plus manual SQL injection, XSS and path traversal. Save the alerts to `lab5/zap-baseline.html` and note which succeeded.

### Part B – WAF in detection-only (about 45 min)

Deploy the WAF (Nginx, ModSecurity and the OWASP Core Rule Set) as a Deployment in the `waf` namespace, behind Traefik and in front of the shop, in detection-only mode (`SecRuleEngine DetectionOnly`). Replay your Part A attacks and read the audit log:

```bash
kubectl -n waf logs deploy/waf -c modsecurity | grep -i "ModSecurity:" > lab5/waf-detection.log
```

Record which attacks the rules would have blocked.

### Part C – Blocking, paranoia 1 then 2 (about 45 min)

Switch to `SecRuleEngine On` at paranoia level 1, replay the attacks plus a few minutes of normal shopping, and record blocked attacks and false positives. Raise to paranoia level 2 and repeat. Fill in `lab5/blocked-vs-missed.md`:

| Attack | Detection-only | Blocking PL1 | Blocking PL2 |
| --- | --- | --- | --- |
| SQL injection |  |  |  |
| XSS |  |  |  |
| Path traversal |  |  |  |
| Normal checkout (false positive?) |  |  |  |

### Part D – Tune (about 30 min)

Write one rule exclusion for a false positive you saw, and one custom rule for a Lab 2 threat the Core Rule Set misses. Save both to `lab5/custom-rules.conf` with a comment explaining each.

### Part E – Default-deny NetworkPolicy (about 45 min)

Apply a default-deny policy to `shop`, `api` and `data`, then allow only the flows your data-flow diagram shows: Traefik to the WAF, the WAF to the shop, the shop to the API, the API to Postgres, and DNS. Save them to `lab5/netpol/`.

```bash
kubectl apply -f lab5/netpol/
# From a test pod in api, Postgres should be reachable; from one in shop, it should not
kubectl -n api run t --rm -it --restart=Never --image=busybox -- nc -zv postgres.data 5432   # want: open
kubectl -n shop run t --rm -it --restart=Never --image=busybox -- nc -zv postgres.data 5432  # want: blocked
```

Save the two results to `lab5/netpol/proof.txt`.

### Part F – Mesh mTLS and authorization (about 60 min)

Install Istio in ambient mode from the starter values, then enroll the application namespaces:

```bash
kubectl label ns shop api data istio.io/dataplane-mode=ambient
```

Traffic will break, because your default-deny policy does not yet allow the mesh's port 15008. Fix it by adding 15008 to the relevant NetworkPolicies, and say in your report why this was necessary. Then turn on strict mTLS and write authorization policies so that only the API's service account reaches Postgres and only the WAF reaches the shop. Prove each:

```bash
# Allowed and denied, by identity
lab5/mesh/allowed.txt    # API identity to Postgres: allowed
lab5/mesh/denied.txt     # shop identity to Postgres: denied by authorization policy
```

Show the mesh certificate on a live connection and save it to `lab5/mesh/cert.txt`.

```bash
git add lab5/ app/
git commit -m "Lab 5: WAF tuned, default-deny network policy, mesh mTLS and authz"
git push
git tag lab5-submit
git push origin lab5-submit
```

### Deliverables checklist

- `lab5/zap-baseline.html` and `waf-detection.log`
- `lab5/blocked-vs-missed.md` across detection, PL1 and PL2, with false positives
- `lab5/custom-rules.conf` with one exclusion and one custom rule
- `lab5/netpol/` with default-deny plus allow rules, and `proof.txt`
- `lab5/mesh/` with `allowed.txt`, `denied.txt` and `cert.txt`, and the port-15008 explanation in the report
- Residual risks a WAF and a mesh cannot address, in the report; tag `lab5-submit` pushed

### Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Everything breaks after enrolling in ambient | Default-deny blocks mesh port 15008 | Add 15008 to the namespace NetworkPolicies (this is Part F's lesson) |
| istiod will not start on the VM | Default resource requests too high for 6 GB | Use the reduced requests in the starter values file |
| The WAF blocks normal checkout | A Core Rule Set false positive | Write a targeted exclusion in Part D, not a blanket disable |
| Authorization policy has no effect | Namespace not in the mesh, or policy in the wrong namespace | Confirm the dataplane-mode label and the policy's namespace |
| nc test always succeeds | The CNI is not enforcing policy, or the policy did not apply | Check the policy applied and that k3s's CNI enforces NetworkPolicy |

## Instructor notes

Lab 5 is where the mesh and network policy interact, and the port-15008 lesson is the point, not an accident. Rehearse it on the dry-run VM, since it is the most common place students get stuck.

### Starter additions for Week 5

| Path | Contents |
| --- | --- |
| `app/waf/` | The Nginx, ModSecurity and OWASP Core Rule Set Deployment, starting in detection-only mode, behind Traefik and in front of the shop |
| `app/mesh/istio-values.yaml` | Istio ambient install values with reduced istiod resource requests for a 6 GB VM |
| `lab5/netpol/example-deny.yaml` | A default-deny policy for one namespace as a worked example |
| `lab5/README.md` | The hostnames and the exact paranoia-level setting to change |

### Ambient-mode gotchas

- The intended failure is in Part F: a default-deny NetworkPolicy blocks mesh traffic on port 15008 until students add it. Do not pre-add 15008 to the starter policies; students must diagnose and fix it, and explain why in the report.
- Confirm k3s's bundled CNI enforces NetworkPolicy in your build. If it does not, enable a policy-enforcing CNI during cluster setup, or the Part E proofs will not work.
- Health probes and DNS also need allow rules; the example policy shows the pattern.

### Expected results

- Detection-only logs the SQLi, XSS and traversal attempts; blocking at PL1 stops most; PL2 stops more but raises false positives on normal traffic.
- After default-deny plus allow rules, a test pod in `api` reaches Postgres and one in `shop` does not.
- After the authorization policy, only the API's identity reaches Postgres even from within the mesh.


### Problems to expect

- istiod too heavy for a loaded VM: use the reduced requests; students can scale the shop down during install.
- Students disabling a whole Core Rule Set category to clear a false positive: require a targeted exclusion instead, and deduct for blanket disables.
- Confusion between the Part A attacks (against the shop directly) and the tuned WAF: the baseline must be taken before the WAF blocks.