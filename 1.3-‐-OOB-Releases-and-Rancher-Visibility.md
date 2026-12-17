## What are OOB (Out-of-Band) Releases?

OOB releases are chart versions released outside the standard Rancher release cycle. They allow chart bug fixes and features to reach users faster.

## Common Issue: "Why don't I see the latest chart version in my Apps page?"

### Root Cause

Rancher's chart catalog uses a cached index that refreshes periodically. When you install Rancher, it ships with the index state from the time that Rancher version was built.

If a chart OOB release is published *after* your Rancher version shipped, that version won't appear in the UI until the index refreshes.

### Example

- Rancher 2.10.11 released with Fleet 105.1.5
- Fleet 105.1.6 OOB release published later
- Rancher 2.10.11 installations won't see 105.1.6 in the Apps page until the rancher-charts index refreshes

## Solutions

### Option 1: Manual Refresh (Immediate)

1. Navigate to **Apps > Repositories**
2. Find the **rancher-charts** repository
3. Click the refresh button (⟳)
4. Wait ~30 seconds
5. Go back to **Apps > Installed Apps** — the new chart version should now appear

See official docs: [Refresh Chart Repositories](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/helm-charts-in-rancher#refresh-chart-repositories)

### Option 2: Wait for Auto-Refresh

The rancher-charts repository automatically refreshes on a schedule:

For refresh intervals specific to your Rancher version, check the `pkg/catalogv2` package at your release tag or release branch in the [rancher/rancher](https://github.com/rancher/rancher) repository.

## Technical Details

- **Index storage**: ConfigMaps in `cattle-system` namespace (gzip-compressed, chunked)
- **Refresh trigger**: `pkg/controllers/dashboard/helm/repo.go` — watches ClusterRepo CRs
- **Interval configuration**: `ClusterRepo.Spec.RefreshInterval` (default: 3600 seconds for Git/HTTP)
- **System chart sync**: `pkg/catalogv2/system/system.go` — only installs versions from Rancher's build-time `build.yaml`