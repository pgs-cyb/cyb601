# Week 7 – DevSecOps and software supply chain security

Week 7 has students build a pipeline that ships only scanned, signed and inventoried images, and a cluster that refuses anything else. It also carries the second summative. CLOs 6 and 7.

## Slides of Week 7
[Week-7 Slide](CYB601-Week7.pdf)


## Assignments

Week 7 has four pieces of work: the discussion, the Google Skills lab, Lab 7 and Summative 2. All are due by Sunday at 11:59 p.m. Pacific, except the primary discussion post, due Thursday. Like Week 4, this is a heavier week; start the lab early, because the report depends on it.

### Discussion (20 pts)

**Prompt.** SolarWinds compromised the build, Log4Shell was a flaw in a trusted dependency, and xz-utils was a maintainer takeover. For each, state which control (SAST, SCA, SBOM, signing, provenance, admission control, reproducible builds) would have prevented or shortened it, and which would have done nothing. Conclude with what automation cannot fix.

**What a full-marks post does**

- Maps each incident to a specific control, with a reason, and names a control that would not have helped.
- Draws the distinction between a compromised build, a vulnerable dependency and a human takeover.
- Ends with a clear, defensible claim about the limits of automation.
- Cites at least one primary source beyond Anderson, in APA 7, in at least 200 words.
- Replies to two classmates (50 words or more each), engaging with their mappings.

### Google Skills lab (20 pts)

*Using DevSecOps in Your Google Cloud Environment.* Upload the badge or summary screen showing your name, plus 3–5 sentences comparing Artifact Registry scanning and Binary Authorization with your Trivy, Cosign and Kyverno gates. What does the managed service give you, and what do you control yourself?

### Lab 7 submission (40 pts)

- Push your work and the tag `lab7-submit`.
- Upload a 2-page lab report PDF: the pipeline stages and what each caught; the signing demo (verify passing, then failing on a tampered image); the red and green build links; the admission rejection; and your triage table.
- Grading uses the engineering lab rubric.

### Summative 2 (60 pts) – see the next section for the full brief.

## Hands-on Lab 7: Signed pipeline, GitOps and admission control (40 pts, about 5 h)

You build a GitHub Actions pipeline that scans, builds, inventories and signs the image, then make the cluster pull its own deployments through GitOps and refuse anything that is not signed and compliant.

**Before you start:** your repository's build workflow from Lab 4; a GitHub account with Actions enabled; `cosign`, `syft` and `conftest` available; the Lab 7 starter additions (the workflow skeleton and the Flux and Kyverno manifests). Confirm your cluster can reach the registry and Sigstore (outbound 443), since keyless signing contacts Sigstore's public services.

The two gates you connect:

![Lab 7 pipeline to admission gates](lab7_pipeline_to_admission_two_gates.png)

### Part A – Pipeline stages (about 60 min)

Extend `.github/workflows/ci.yaml` to run on every pull request, in this order. Each stage fails the build on a serious finding.

1. gitleaks (secrets in the diff)
2. Semgrep (SAST)
3. Trivy filesystem scan (dependencies)
4. Checkov on your Terraform and Kubernetes manifests (IaC)
5. image build
6. Trivy image scan
7. ZAP baseline against the container in the runner (DAST)

Save a link to a passing run and a failing run in your report.

### Part B – SBOM (about 20 min)

Generate a CycloneDX SBOM with Syft and attach it to the image as an attestation:

```bash
syft YOUR_IMAGE -o cyclonedx-json > lab7/sbom.cdx.json
cosign attest --predicate lab7/sbom.cdx.json --type cyclonedx YOUR_IMAGE
```

### Part C – Sign and verify (about 30 min)

Sign the image with Cosign keyless signing, then show verify passing and failing:

```bash
cosign sign YOUR_IMAGE
cosign verify YOUR_IMAGE --certificate-identity-regexp '.*' --certificate-oidc-issuer-regexp '.*' | tee lab7/verify-pass.txt
# Tamper: rebuild or repush a different image to the same tag, then
cosign verify TAMPERED_IMAGE ... | tee lab7/verify-fail.txt   # expected: fails
```

In your report, use the specific identity and issuer for your workflow rather than the permissive regex above.

### Part D – Policy as code (about 30 min)

Write a Conftest (Rego) policy in `lab7/policy/` that fails the build on any critical CVE, an image running as root, or a missing SBOM. Wire it into the pipeline and show one red and one green build:

```bash
conftest test lab7/evidence/trivy-image.json -p lab7/policy/
```

### Part E – GitOps with Flux (about 30 min)

Install Flux from the starter manifests and point it at your repository. The pipeline updates the deployed image digest by pull request; Flux reconciles it into the cluster. Show Flux deploying a new digest, and confirm nothing connects into the cluster (the connection is outbound, from Flux to GitHub). Save `lab7/flux/reconcile.txt`.

### Part F – Admission control with Kyverno (about 45 min)

Install Kyverno and write policies in `lab7/kyverno/` that:

- admit only images signed by your workflow's identity (verifyImages)
- require a non-root user and resource limits
- generate a default-deny NetworkPolicy in every new namespace

Show one deployment rejected (unsigned or root) and one admitted:

```bash
kubectl apply -f lab7/kyverno/test-unsigned.yaml   # expected: rejected
kubectl apply -f lab7/kyverno/test-signed.yaml     # expected: admitted
```

Save both results to `lab7/kyverno/proof.txt`, and connect this gate to the pipeline's signing step in your report.

### Part G – Triage (about 20 min)

From all findings across the pipeline, pick ten. Classify each as true positive, false positive or accepted risk in `lab7/triage.md`, and fix at least three in code.

| Finding | Source | Verdict | Action |
| --- | --- | --- | --- |
|  |  |  |  |

```bash
git add .github/ lab7/ app/
git commit -m "Lab 7: signed pipeline, SBOM, GitOps, admission control"
git push
git tag lab7-submit
git push origin lab7-submit
```

### Deliverables checklist

- `.github/workflows/ci.yaml` with all seven stages, plus links to a red and a green run
- `lab7/sbom.cdx.json` attached to the image
- `lab7/verify-pass.txt` and `verify-fail.txt`
- `lab7/policy/` Rego and a red-and-green Conftest result
- `lab7/flux/reconcile.txt`
- `lab7/kyverno/` policies and `proof.txt` with a rejected and an admitted deploy
- `lab7/triage.md` with ten findings classified and three fixed; tag `lab7-submit` pushed

### Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Keyless signing fails | Cluster or runner cannot reach Sigstore | Allow outbound 443 to the Sigstore services |
| Kyverno admits an unsigned image | verifyImages identity too permissive, or policy in audit mode | Set the exact identity and issuer; set the policy to enforce |
| Flux never reconciles | Wrong repository URL or missing deploy key | Check the GitRepository source and its credentials |
| The pipeline cannot reach the cluster | GitHub-hosted runners have no inbound path to a private cluster | Use GitOps (Flux pulls); do not try to push from CI into the cluster |
| ZAP baseline times out | The container is not up yet in the runner | Add a readiness wait before the ZAP step |

## Summative Assessment 2: DevSecOps Risk and Verification Report (60 pts)

**Due Sunday of Week 7, 11:59 p.m. Pacific. 4–5 pages plus appendix, APA 7. CLO 7.**

Write an evidence-backed assessment of the pipeline and deployment path you built in Lab 7. This is a verification report an engineering lead would act on, not a lab log. Write it in your own words from your own evidence; disclose any AI use.

### Required sections

1. **Pipeline architecture and trust boundaries** (about half a page): the stages, the GitOps path, and where trust changes hands, with a diagram.
2. **Verification coverage by stage against SSDF practices**: each stage, what it verifies, and the SSDF practice it satisfies. Note what IAST would add that your DAST stage does not.
3. **Findings triage with risk ratings**: your ten findings, each rated and classified as true positive, false positive or accepted risk, with the three you fixed.
4. **SBOM analysis**: the riskiest components in your image and any license issues, drawn from your CycloneDX SBOM.
5. **Artifact integrity and SLSA**: how signing and verification work in your pipeline, the SLSA build level you achieved, and the specific gap to the next level.
6. **The admission gate**: how Kyverno enforces the same signature at deploy time, and why that matters even with CI gates.
7. **Residual risk and a 90-day improvement plan**: what the pipeline still cannot catch, and a prioritized plan with owners.
8. **Appendix**: links to the repository evidence (runs, policies, SBOM, proofs) for every claim.

### Grading rubric (60 pts)

| Criterion | Points | Full marks look like |
| --- | --- | --- |
| Pipeline architecture and coverage | 14 | Every stage is mapped to what it verifies and to an SSDF practice; the IAST gap is identified |
| Findings triage and risk reasoning | 12 | Ratings are justified; true and false positives and accepted risks are distinguished with reasons |
| SBOM and supply-chain analysis | 10 | The riskiest components and license issues are drawn from the actual SBOM |
| Artifact integrity and SLSA | 10 | Signing is explained correctly; the SLSA level and the gap to the next are accurate |
| Residual risk and 90-day plan | 8 | Concrete, prioritized, with owners |
| Professional writing and APA 7 | 6 | Clear structure, correct citations, within the page limit |

### Common deductions

- A lab log instead of an assessment: stages narrated, risks not weighed.
- Triage that lists findings without classifying or justifying them.
- An SBOM section with no reference to the student's own SBOM.
- A claimed SLSA level with no evidence, or no gap analysis.
- Claims in the body with no appendix link.

## Instructor notes

This is the second heavy lab-plus-summative week. The outbound-access and signing setup is the part most likely to block students, so verify it end to end on the dry-run VM.

### Starter additions for Week 7

| Path | Contents |
| --- | --- |
| `.github/workflows/ci.example.yaml` | The seven-stage workflow with two stages wired and the rest marked as gaps |
| `lab7/policy/example.rego` | One worked Conftest rule (block critical CVEs) as a template |
| `app/flux/` | Flux GitRepository and Kustomization manifests pointing at a placeholder repo URL |
| `app/kyverno/` | A verifyImages policy skeleton with the identity left as a marked gap |
| `lab7/README.md` | The registry location, the Sigstore endpoints, and the exact workflow identity string for verification |

### Infrastructure prerequisites

- Confirm outbound 443 from both the runner and the cluster reaches the image registry and the Sigstore public services. Keyless signing and verification fail without it; this is the single most common blocker.
- GitHub-hosted runners cannot reach a private cluster. GitOps is not optional here; it is how the deploy happens without an inbound path.
- If students use GitHub's free tier, confirm Actions minutes are sufficient for a seven-stage workflow run on each pull request.

### Expected results

- A pull request that introduces a secret, a critical CVE or a root image fails at the matching stage.
- `cosign verify` passes on the signed image and fails on a tampered one.
- Kyverno admits the signed image and rejects an unsigned or root one.
- Flux reconciles a new signed digest into the cluster with no inbound connection.

### Problems to expect

- Sigstore unreachable behind the egress filter: the top support ticket; fix the allow-list before term.
- verifyImages set too permissively, so Kyverno admits anything: require the exact workflow identity and enforce mode.
- Students trying to push from CI into the cluster: redirect them to the Flux pull model.
- Running out of Actions minutes mid-term: watch usage, or host a runner.