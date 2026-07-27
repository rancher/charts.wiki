## Overview

Release tracking moved from Confluence tables to YAML files in `automation-core` branch. Chart owners manage release status via PR.

**Location:** [release/version.yaml](https://github.com/rancher/charts/tree/automation-core/release) files on automation-core branch

**Workflow:** Edit YAML → Open PR → Merge 

## Goal

The goal of this new approach is to replace the old Confluence Tables. 

The Confluence Tables had 2 purposes: 
1. The release team needs to know what to release in a given cycle. 
     - Including the QA-Sign-off + UnRC's information that are necessary to release any chart version. 
2. Support Matrix needs to know what was released in that cycle. 

This GitOps workflow aims for the same 2 purposes, nothing more, nothing less. 

---

## File Structure

Each release version has one YAML file:
- `release/2.15.0.yaml` (dev-v2.15)
- `release/2.14.4.yaml` (dev-v2.14)
- `release/2.13.8.yaml` (dev-v2.13)
- `release/2.12.12.yaml` (dev-v2.12)
- `release/2.11.16.yaml` (dev-v2.11)

**Example:**
```yaml
fleet:
  110.0.0+up0.16.0:
    ToRelease: true
    QA: false
    UnRC: false
    Released: false
```

---

## Field Definitions

| Field       | Owner       | Meaning                        | When to flip                                                       |
| ----------- | ----------- | ------------------------------ | ------------------------------------------------------------------ |
| `ToRelease` | Chart owner | Chart will release this cycle  | Ideally at the beginning of the release cycle (begin of the month) |
| `QA`        | Chart owner | QA sign-off complete           | After QA testing passes                                            |
| `UnRC`      | Chart owner | Un-RC'd (production ready)     | After removing RC suffix OR if never had RC                        |
| `Released`  | GHA (auto)  | Chart merged to release branch | Never manually flip                                                |

**Important:** Always flip `UnRC: true` even if chart never had RC suffix.

---

## Step-by-Step Workflow

### 1. Check Your Chart Version

Navigate to automation-core branch:
```bash
git checkout automation-core
git pull origin automation-core
git checkout -b <some_new_branch> 
```

Find your release version file (e.g., `release/2.14.4.yaml` for dev-v2.14):
```bash
cat release/2.14.4.yaml | grep -A 5 "your-chart-name"
```

### 2. Chart Version Missing

If your chart and/or version is not in file:
```yaml
your-chart:
  "its-version":  
    ToRelease: false
    QA: false
    UnRC: false
    Released: false
```

**Action:** Add your chart version manually:
```yaml
your-chart:
  "103.0.5+up1.2.3":
    ToRelease: false
    QA: false
    UnRC: false
    Released: false
```

### 3. Mark Chart for Release

Change `ToRelease: false` → `ToRelease: true`:
```yaml
your-chart:
  "103.0.5+up1.2.3":
    ToRelease: true  # ← Changed
    QA: false
    UnRC: false
    Released: false
```

### 4. QA Sign-Off

After QA testing complete, flip `QA: false` → `QA: true`:
```yaml
your-chart:
  "103.0.5+up1.2.3":
    ToRelease: true
    QA: true  # ← Changed
    UnRC: false
    Released: false
```

### 5. Un-RC

After removing RC suffix (or if never had RC), flip `UnRC: false` → `UnRC: true`:
```yaml
your-chart:
  "103.0.5+up1.2.3":
    ToRelease: true
    QA: true
    UnRC: true  # ← Changed
    Released: false
```

**Note:** Flip `UnRC: true` even if version never had `-rc.X` suffix.

### 6. Merge

- Stage
- Commit
- Push
- Open PR
- Approve
- Merge

---

## Examples

### Example 1: Single Chart Release

**Before:**
```yaml
system-upgrade-controller:
  "<version>":
    ToRelease: false
    QA: false
    UnRC: false
    Released: false
```

**After (all steps complete):**
```yaml
system-upgrade-controller:
  "103.5.0+up1.7.1":
    ToRelease: true
    QA: true
    UnRC: true
    Released: false  # GHA will flip this after merge to release branch
```

### Example 2: Multi-Version (CVE Fix)

Fleet 110.0.0 already released, CVE found, 110.0.1 needed:

```yaml
my-beautiful-chart-here:
  "110.0.0+up0.16.0":
    ToRelease: true
    QA: true
    UnRC: true
    Released: true  # Already released

  "110.0.1+up0.16.1":  # CVE fix
    ToRelease: true
    QA: false  # New QA needed
    UnRC: false  # New UnRC needed
    Released: false
```

### Example 3: Chart Family

Fleet has 3 charts (fleet, fleet-crd, fleet-agent). All release together at same version:

```yaml
fleet:
  "110.0.0+up0.16.0":
    ToRelease: true
    QA: true
    UnRC: true
    Released: false

fleet-crd:
  "110.0.0+up0.16.0":
    ToRelease: true
    QA: true
    UnRC: true
    Released: false

fleet-agent:
  "110.0.0+up0.16.0":
    ToRelease: true
    QA: true
    UnRC: true
    Released: false
```

**Update all 3 in same PR.**

---

## FAQ

**Q: My chart version is not in YAML file?**
A: Add it manually. See "Chart Version Missing" section.

**Q: Never use RC suffix. Still flip UnRC?**
A: Yes. Always flip `UnRC: true` when chart ready for release.

**Q: Multiple versions same chart?**
A: Add both. See "Multi-Version" example.

**Q: Can I flip Released: true?**
A: No. GHA auto-flips after merge to release branch. Never touch this field.

**Q: PR got rejected?**
A: Check CODEOWNERS. release/*.yaml files have no required review - anyone can approve.

**Q: Chart deprecated, don't want to release?**
A: Leave `ToRelease: false`. No action needed.

**Q: What is a version to release?**
A: A version that is present in dev-v2.* branch but not present in the release-v2.* branch, and the chart owner has decided to release it. 

**Q: Can I bump versions in dev branches but not release in this cycle?**
A: Yes, in that case you have 2 options. 
- leave the `ToRelease` field as `false`
- omit the chart version in the release tracking yaml completely. 

The first option (`ToRelease: false`) is deeply appreciated as it leaves no doubt for the release team whether the team forgot about it or not. 

