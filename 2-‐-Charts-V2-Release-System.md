### Overview

This system is live for 2.16+ Rancher Minors. 
Everything in 2.15 and earlier is in the old system. 

Three workflows, run manually in this order. Each one opens a pull request, and the next one starts only after that pull request is merged.

| Order | Workflow         | Moves                                                                       | Pull request to | Default run | Details                                                                                             |
| ----- | ---------------- | --------------------------------------------------------------------------- | --------------- | ----------- | --------------------------------------------------------------------------------------------------- |
| 1     | `legacy-import`  | versions released on the old system, into the staging registry and catalog  | `staging`       | **real**    | Replaces the old forward-porting system adapting it to the new 2 branch strategy                    |
| 2     | `legacy-release` | those versions, from staging to production                                  | `production`    | **real**    | Same as above but for the production branch                                                         |
| 3     | `chart-released` | the charts of the new system, with their images, from staging to production | `production`    | dry run     | The safest of the three: every chart was already validated by the many checks that run when it is shipped to `staging`. It also defaults to a dry run and only one account can start it. A first dry run is still advised |

> **Warning:** workflows 2 and 3 write the production registry (`registry.suse.com`) while they run, not when the pull request is merged, and workflow 1 does the same to the staging registry. A copied chart or image cannot be taken back. Always do the dry run first, and always set `dry_run` explicitly.

### Before you start

- The charts to release are merged into `staging` (see the chart owner guide in the cargueiro repository).
- You have access to run workflows on rancher/charts. `chart-released` currently runs only for one account, set in the workflow.
- The images of the new chart versions are pushed to Docker Hub. `chart-released` releases nothing if any is missing.

### Step 1: import the legacy versions

1. Dry run:
<img width="885" height="333" alt="image" src="https://github.com/user-attachments/assets/1fabacc4-8c94-406c-9575-7afbd0ac664b" />
2. Inspect the log of the run.  If all charts that need to be imported are ok, proceed. 
3. Real run: run the same workflow again with `dry_run` set to false.
4. Review the pull request to `staging`, get the approval and merge it.
5. Example of a merged pull request: https://github.com/rancher/charts/pull/9936

If nothing is new, no pull request is opened.

### Step 2: release the legacy versions

1. Dry run:
<img width="890" height="432" alt="image" src="https://github.com/user-attachments/assets/ad05ce2e-4f8e-4581-a91b-3d3d1477b9b8" />
2. Inspect the log of the run. 
3. Real run: run the same workflow again with `dry_run` set to false.
   If there is too much to copy in one run, release one family at a time with the `family` input.
4. Review the pull request to `production`, get the approval, wait for the required check and merge it.
5. Example of a merged pull request: https://github.com/rancher/charts/pull/9943

### Step 3: release the new charts

1. Dry run (the default):
<img width="890" height="432" alt="image" src="https://github.com/user-attachments/assets/73ae6f39-0a93-4c90-a689-44bc9b021681" />
2. Inspect the log: the versions that would be released. 
3. Real run: run the same workflow again with `dry_run` set to false. The `family` input releases one family only.
4. In the log, check that every version went through. The summary line near the end looks like `images: copied 5, already in production 20, signatures copied for 5`: the first and the last numbers must match. Images that were already in production are not covered.
5. Review the pull request to `production`, get the approval, wait for the required check and merge it.
6. Example of a merged pull request: https://github.com/rancher/charts/pull/9939

### After each merge into `production` (automatic)

- The release branch that the git mirror serves is moved to the head of `production`.
- GitHub Pages publishes the index at `https://charts.rancher.io`.

Check that the new versions are in the published index:
```
curl -s https://charts.rancher.io/index.yaml | grep "version: <the version>"
```

### Next: rancher-assets

Merging into `production` does **not** start rancher-assets. Start its pull request builder by hand, or wait for its schedule. See the rancher-assets documentation.

### When something fails

- **A run fails on some versions:** what went through is in the pull request. Fix the cause and run again: what is already in production is not copied again.
- **The signatures of an image fail to copy:** do **not** just run again. The image is already in production, so the next run skips it and releases the chart unsigned, with no error. First run the `cargueiro copy-image-signatures` command that the error prints.
- **A tag holds other content in production:** it is reported as a conflict and never replaced. 