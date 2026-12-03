# renov-trivy-ddojo

Reference repo for the WellDev dependency-scanning pilot. It shows how a team adds
**Trivy** (vulnerabilities), **Renovate** (available updates, dry run only) and
**DefectDojo** (central findings) to its own repository.

The manifests in the root (`package.json`, `Gemfile`, `pom.xml`, `requirements.txt`, …) are
deliberately outdated sample dependencies so the scanners have something to find.

## What runs

One workflow, `.github/workflows/security-scan.yml`, with four jobs:

| Job | When | Output |
|---|---|---|
| `trivy` | PRs, pushes to `main`, nightly, manual | `trivy-report` artifact |
| `renovate` | pushes, nightly, manual | `renovate-report` artifact + job summary of the updates Renovate *would* propose |
| `osv-scanner` | pushes, nightly, manual | under evaluation next to Trivy; `osv-report` artifact |
| `defectdojo` | after the scans (not on PRs) | Trivy and OSV findings in DefectDojo (product type `Pilot`, product = repo name) |

Renovate runs with `RENOVATE_DRY_RUN=full`: it **never creates branches or pull requests**.
Approaches that were tried and dropped are left in the workflow as comments.

## Adding it to your repo

1. Copy into your repo:
   - `.github/workflows/security-scan.yml`
   - `renovate.json` (adjust if you need to)
2. Commit your lockfiles (`package-lock.json`, `Gemfile.lock`, `poetry.lock`, …). Trivy scans them;
   nothing is installed in CI.
3. Add repository secrets (Settings → Secrets and variables → Actions):
   - `DEFECTDOJO_URL`, e.g. `https://defectdojo.example.com`
   - `DEFECTDOJO_TOKEN`, a DefectDojo API v2 token
   Without them the scans still run; only the DefectDojo upload is skipped with a warning.
4. Run the workflow once by hand (Actions → Security scan → Run workflow) and check:
   - the job is green and the artifact is attached,
   - the `defectdojo` job prints `DefectDojo accepted Trivy Scan (test id …)`,
   - your repo shows up as a product in DefectDojo (product type `Pilot`).

## Settings

| Where | Setting | Default |
|---|---|---|
| workflow `env` | `FAIL_ON_SEVERITY` | empty = report only. `CRITICAL` fails the job on fixable criticals |
| workflow `env` | `TRIVY_VERSION`, `RENOVATE_VERSION`, `OSV_SCANNER_VERSION` | pinned; bump deliberately |
| `defectdojo` job `env` | `DEFECTDOJO_PRODUCT_TYPE`, `DEFECTDOJO_PRODUCT` | `Pilot`, repository name |
| `renovate.json` | `minimumReleaseAge` | `7 days` (WellDev cooldown), skipped for security fixes |
