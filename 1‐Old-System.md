# Developing

Valid until 2.15 only. 

## Introducing a new package

Introducing a new package usually requires 2 steps: 
- creating a directory under `packages` 
- fill a `package.yaml`.

The following utility script can be used to create the necessary `package.yaml` file in the right location:

```shell
PACKAGE=<packageName> # can be nested, e.g. rancher-monitoring/rancher-windows-exporter is acceptable
mkdir -p packages/${PACKAGE}
touch packages/${PACKAGE}/package.yaml
```

Once the `packages/${PACKAGE}/package.yaml` file has been created, you must fill it in. A full explanation of the expected fields in the `package.yaml` can be found under [2-Packages](https://github.com/rancher/charts/wiki/2%E2%80%90Packages); however, here are some simple standard configurations you can use:

##### Local Chart

```yaml
url: local
# Depending on your organization, one of the following two fields might also need to be provided
# version: x.y.z
# packageVersion: 1
```

*Note: For local charts, you must also commit the Helm chart itself under `packages/${PACKAGE}/charts`.*

##### Upstream Chart Types

From a Git Repository

```yaml
url: https://github.com/ORG/REPO.git
commit: xXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxX
subdirectory: charts/mychart # optional
# Depending on your organization, one of the following two fields might also need to be provided
# version: x.y.z
# packageVersion: 1
```

From a Chart Archive

```yaml
url: https://github.com/ORG/REPO/releases/download/VERSION/CHART.tgz
subdirectory: charts/mychart # optional
# Depending on your organization, one of the following two fields might also need to be provided
# version: x.y.z
# packageVersion: 1
```

---

## Making Changes To Packages

As a developer making changes to a particular package, you will usually follow the following steps:

0. If you are working with a single `Package`, set `export PACKAGE=<packageName>`
   - Note: This informs the scripts that you only want to change a particular package. This will prevent the scripts from running commands on every package in this repository.
   - Note: Starting v0.3.0 of the scripts, `PACKAGE` can refer to a nested structure (e.g., place packages under `packages/my-stuff/package-1` and `packages/my-stuff/package-2`). To target all packages in this nested structure, set `PACKAGE=my-stuff`. If you want to target a specific package in this nested structure, set `PACKAGE=my-stuff/package-1`. It should be noted, however, that `make patch` will **only** work if you point to a specific package, so setting `PACKAGE=my-stuff` would cause it to fail.
1. If necessary, update the `version` or `packageVersion` field in the `package.yaml`. Then run `make charts` and commit the changes.
   - Note: It is recommended that your commit message says something along the lines of `Bump ${PACKAGE} version to ${NEW_VERSION}`.
2. Run `make prepare`. This will produce a chart under `packages/${PACKAGE}/charts` that will serve as your working copy of the chart.
3. Make modifications **directly** to the working copy of the chart in `packages/${PACKAGE}/charts`.
   - Note: **Do not modify `charts/${PACKAGE}/${CHART}/${VERSION}/` directly** since it will be overridden by changes to `packages/${PACKAGE}/charts`.
4. When happy with your changes, run `make patch`. This will automatically construct a `packages/${PACKAGE}/generated-changes` directory after assessing your current working directory in `packages/${PACKAGE}/charts`.
   - Note: **You should never directly modify `packages/${PACKAGE}/generated-changes`** unless you are trying to change `packages/${PACKAGE}/generated-changes/dependencies` to update your chart dependencies. This directory is automatically constructed/destroyed by `make patch` to save the least information necessary to reconstruct your working directory on a `make prepare`.
5. Run `make clean` to clean up your working directory. Then, commit your changes to Git with a commit message that indicates what you have changed.
   - Note: **To avoid losing unsaved changes, do not run `make clean` unless you have already run `make patch`.** `make clean` will delete the `packages/${PACKAGE}/charts` directory, so any modifications you made to the working copy of the chart will be lost.
6. To test your changes, run `make charts`. This will automatically create an `assets/${PACKAGE}/${CHART}-${VERSION}.tgz`, the `charts/${PACKAGE}/${CHART}/${VERSION}/` directory, and create or modify an existing `index.yaml`. Commit these changes to Git, usually with a commit titled `make charts`.
   - Note: If you push the `make charts` commit to a repository, that repository would be a valid Helm repository to serve your chart.

If you need to make additional changes after testing, repeat steps 2-6.

If your repository is configured to use upstream validation (e.g., check if `validation.url` and `validation.branch` is specified in the root `configuration.yaml`), you will also need to add this new chart's name and version to the `release.yaml` or else you will fail CI. If you run `make validate` locally, it will automatically generate this file for you.

For more information on how to do this or why this is required, please see [4-Validation](https://github.com/rancher/charts/wiki/4%E2%80%90Validation).

Otherwise, you are ready to make a PR!

### Rebasing An Existing Package

For forked charts only (e.g. any chart where the `package.yaml` does not have `url: local`), currently the scripts do not have good support for rebasing charts to a new upstream.

The reason why this is the case is that the patch files defined under `packages/${PACKAGE}/generated-changes/patch/*` are based on the old upstream, so when you change the URL it is unable to reconcile how to apply the patch.

Therefore, the best way to currently rebase is to follow the following workflow:

0. Set `PACKAGE=<packageName>` pointing to the specific package you want to work with.
1. If the chart has not been released yet, delete your existing charts, assets, and `index.yaml` entries corresponding to the chart you are rebasing by running `CHART=<chart> VERSION=<version> make remove` for each chart (e.g. if you have a chart that also packages a CRD chart, you will need to run `make remove` twice for the main chart and the CRD chart). Then, commit your changes to Git with a commit message that says "Remove charts/assets for <CHART> <VERSION>"
2. Without making any other changes, run `make prepare`. This will apply your existing patches on your existing upstream to produce `packages/${PACKAGE}/${workingDir}` (usually `packages/${PACKAGE}/charts`).
3. Modify the `package.yaml` to point to your new upstream.
4. Run `make patch`. This will destroy the current contents of `packages/${PACKAGE}/generated-changes` and reconstruct everything as if you were patching the new upstream with your **existing** chart.
5. Run `make clean`. Then, commit your changes to Git with a commit message that says "Rebase <PACKAGE> from <OLD_REF> to <NEW_REF>"; this will make it easier for reviewers to see what you actually introduced in the next commit.
6. Follow the same developer workflow as defined under `Making Changes to Packages` to change the version, add back in changes introduced by upstream, and generate charts / assets.

Once these steps are compplete, you should have something similar to the following four commits:
1. "Remove charts/assets for <CHART> <VERSION>"
2. "Rebase <PACKAGE> from <OLD_REF> to <NEW_REF>"
3. "Add changes from rebasing <CHART> to <NEW_VERSION>"
4. "make charts"

As a result, developers reviewing your chart can see changes made to `packages/` by reviewing changes between commit 2 and commit 3; they can also inspect changes introduced to `charts/` by viewing the overall diff on the PR, since the old assets will show as renamed / modified.

You are ready to make a PR!

### Known Issue: Making Changes to the Version of an Existing Package

If you are working with a repository using `charts-build-scripts` that uses remote validation (e.g. `validate.url` and `validate.branch` are provided in the `configuration.yaml`) and you are making a change that would modify the version of an existing package (e.g. replacing a version like `0.1.2-rc3` with `0.1.2-rc4`), please see the section `Modifying Chart Versions That Exist In Upstream` within [4-Validation](https://github.com/rancher/charts/wiki/4%E2%80%90Validation) for how to ensure CI still passes after making your change.


---

## Versioning Packages

Generally, repositories that are using `charts-build-scripts` use one of the following two types of built-in versioning schemes for packages:

### Version

This versioning scheme is used if `version` is specified in the `package.yaml`.

If a valid semver for `version` is provided, the final version of the chart will be the same as the `version` provided.

The only caveat is that **if** the main chart corresponds to some upstream chart whose chart version is not the same as the `version` provided, then the upstream version will be appended as a build annotation following the pattern `<version>+up<upstreamVersion>`.

*e.g. If `version` is 100.0.0 and the upstream chart's version is `1.2.3`, the final version will be `100.0.0+up1.2.3`.*

### PackageVersion

This versioning scheme is used if `packageVersion` is specified in the `package.yaml`.

If a two-digit `packageVersion` is provided, the final version of the chart that is produced under the generated assets will be the same as the version specified by the main chart in the package, except the patch version of will be `int(originalPatchVersion * 100 + packageVersion)`.

Examples:
- If the main chart version is `1.2.3` and the packageVersion is `1`, the final chart version will be `1.2.301`.
- If the main chart version is `1.2.3` and the packageVersion is `56`, the final chart version will be `1.2.356`.
- If the main chart version is `2.1.0` and the packageVersion is `12`, the final chart version will be `2.1.12`.
  - *Note: It is not `2.1.012` since a leading zero in the patch version is invalid semver.*

#### When should I update the packageVersion?

You should generally update the `packageVersion` **once per release**.

If the chart version you are currently modifying has already been released before, you should **bump the `packageVersion` by 1** to ensure you aren't modifying an already released chart.

*e.g. if chart version `1.2.301` is released, bumping the `packageVersion` to `2` will result in `1.2.302` being released next.*

If the chart version you are currently modifying has never been released before, you should **reset the `packageVersion` to 1**.

*e.g. if chart version `1.2.301` is released, but you are currently working on releasing a package based on `1.3.0`, you should reset the `packageVersion` to `1` to release `1.3.1`.*

*Note: You should reset the packageVersion to 1 instead of 0 since the scripts will always introduce at least one change to the chart.*

---

## Updating Dependencies and Subcharts

The scripts that maintain this repository natively support managing dependencies / sub-charts for Helm charts.

Subcharts can be added by creating a file under `packages/${PACKAGE}/generated-changes/dependencies/${SUBCHART}/dependency.yaml`.

The following utility script can be used to create the necessary `dependency.yaml` file in the right location:

```shell
PACKAGE=<packageName>
SUBCHART=<subchartName>
mkdir -p packages/${PACKAGE}/generated-changes/dependencies/${SUBCHART}
touch packages/${PACKAGE}/generated-changes/dependencies/${SUBCHART}/dependency.yaml
```

Once the `dependency.yaml` file has been created, you will need to fill it in. The `dependency.yaml` supports a **subset** of `package.yaml` fields (namely, those associated with `UpstreamOptions`; i.e. you can specify local charts, GitHub Repositories, or Chart Archives). More information on UpstreamOptions can be found in [2-Packages](https://github.com/rancher/charts/wiki/2%E2%80%90Packages).

Once declared, `make prepare` will automatically pull in your dependency under `packages/${PACKAGE}/charts/charts` and add a corresponding entry to the `packages/${PACKAGE}/charts/Chart.yaml` (or `requirement.yaml`, for Helm charts using the older `apiVersion: v1`). You will also be able to patch your dependency from there as if it was part of the original main chart.

*Note: The name of your subchart, and the alias you can use to override settings of your subchart from the main chart, will be dependent on the name of the directory you place the `dependency.yaml` in. For example, if you created your `dependency.yaml` under `packages/mypackage/generated-changes/dependencies/mydep/dependency.yaml` and ran `PACKAGE=mypackage make prepare`, all subchart settings will be located under the main chart's `values.yaml` under `mydep.*` (e.g. `mydep.enabled`), even if the chart `mydep` points to is named something else.*

*Note: A common practice for managing dependencies via these scripts is to keep the actual patches on the dependency in a separate package and refer to it in your main chart. To take this approach, declare your dependency as a separate packages under `packages/${DEPENDENCY}` and simply specify `url: packages/${DEPENDENCY}` in the `dependency.yaml` of your main chart. Then, on a `make prepare`, it will prepare the dependency's package first and pull it in on trying to prepare the main chart. It should also be noted that it is the developer's responsibility to ensure that no cyclical dependencies are introduced in this fashion.*

*Note: if you manage a dependency as a separate package, it's often a good idea to set `doNotRelease: true` on that dependency package's `package.yaml` to indicate that the dependency should not be independently released. This prevents `make charts` from generating assets for the dependency, since it will already be packaged directly into your main chart.*

*Note: When adding net-new dependencies, a PR must first be raised and merged in the `rancher/Rancher` repository with the required updates to the `rancher/pkg/image/origins.go` file. This file must be updated with the name of the dependency (without any version information) and the Github repository URL from where the image originates from. This information is used to generate an artifact during Rancher releases, and failure to provide it will interfere with Rancher's CI. This file does not need to be updated when bumping versions of released dependencies.*

#### Known Issue: Managed Files

In any Helm chart managed by these scripts, we consider the `Chart.yaml` / `requirements.yaml` to be `Managed Files` since they are the only files that end up going through a three-way merge.

Specifically, the three-way merge occurs because there are three parties involved in applying changes on a `make prepare`:
1. The upstream chart source, which provides the base `Chart.yaml` / `requirements.yaml`
2. The scripts themselves, which make changes to support adding in dependencies based on those specified under `generated-changes/dependencies`.
3. The user, who commits patches to those files after running `make patch`

As a result, on updating dependencies for charts, these files are prone to having conflicts.

The only workaround for this issue is to delete the patch files manually (e.g. `rm packages/${PACKAGE}/generated-changes/patch/Chart.yaml.patch` and/or `rm packages/${PACKAGE}/generated-changes/patch/requirements.yaml.patch`), run `make prepare`, and redo the patches you added to these files manually.

---

## Making Changes to Released Charts

> Use this as a last resort only; changing an already released chart may affect users who are already using it. Consult with your product team always. 

If a chart version that you want to make changes to has already been released (i.e. the chart already exists in `charts/`, `assets/` and `index.yaml` and the `Package` that was tracking that chart version has moved on to a future version), you will usually follow the following steps:

1. Make the change directly to the `charts/{chart}/{version}` files
2. Run `make zip` to automatically zip up `charts/{chart}/{version}` -> `assets/{chart}-{version}.tgz` and update the `index.yaml`. This might also introduce some changes to `charts/{chart}/{version}`, such as when you add an annotation to `charts/{chart}/{version}/Chart.yaml` that needs to be re-ordered alphabetically.

In addition, if your repository is configured to use upstream validation (e.g. check if `validation.url` and `validation.branch` is specified in the root `configuration.yaml`), you will also need to add this modified chart's name and version to the `release.yaml` or else you will fail CI. If you run `make validate` locally, it will automatically generate this file for you.

For more information on how to do this or why this is required, please see [4-Validation](https://github.com/rancher/charts/wiki/4%E2%80%90Validation).

Otherwise, you are ready to make a PR!

### Troubleshooting

Open up an issue on [https://github.com/rancher/charts-build-scripts](https://github.com/rancher/charts-build-scripts).

---

# Package

## What is a Package?

A Package represents a grouping of one or more Helm Charts. It is declared within `packages/<package>/package.yaml` with the following spec:

```(yaml)
version: # The version of the generated chart. This value will override the upstream chart's version. Mutually exclusive with packageVersion
packageVersion: 1 # The value range is from 1 to 99. Mutually exclusive with version
workingDir: # The directory within your package that will contain your working copy of the chart (e.g. charts)
url: # A URL pointing to an UpstreamConfiguration
subdirectory: # Optional field for a specific subdirectory for all upstreams
commit: # Optional field for a specific commit if your URL point to a Github Repository
doNotRelease: # Optional field to specify that this chart should not produce any generated changes on running `make charts`.
additionalCharts:
# These contain other charts that you would like to package alongside this chart
- workingDir: # same as above
  upstreamOptions:
    # Mutually exclusive with crdOptions
    url: # same as above
    subdirectory: # optional, same as above
    commit: # optional, same as above
  crdOptions:
    # Mutually exclusive with upstreamOptions
    templateDirectory: # A directory within packages/<package>/template that will contain a template for your CRD chart
    crdDirectory: # Where to place your CRDs within a CRD chart (e.g., crds for default charts)
    addCRDValidationToMainChart: # Whether to add additional validation to your main chart to check that the CRD chart is installed.
```

As seen in the spec above, every Package must have exactly one Chart designated as a main Chart (multiple main Charts are not supported at this time) and all other Charts will be considered `AdditionalCharts`.

## UpstreamOptions

Charts or AdditionalCharts can provide UpstreamOptions with the following possible configurations:
- Chart Archive: provide the `url` and optionally `subdirectory`
- Github Repository: provide the `url` (e.g. `https://github.com/rancher/charts-build-scripts.git`) and optionally a `subdirectory` and a `commit`
- Package: provide a `url: packages/<package>` and the main Chart from that package can be pulled. You should ensure that a loop is not introduced.
- Local: provide `url: local` and the package will assume the contents of `workingDir` are exactly the chart you want to use.

### Additional Charts CRD Options

AdditionalCharts can provide CRDOptions instead of UpstreamOptions. These CRDOptions allow the scripts to automatically construct a CRD chart from your main Chart's contents based on the template provided.

A CRD Chart is a Helm Chart whose sole purpose is to install CRDs onto a cluster before the main Chart is installed.

You should not need a CRD chart if your main chart has the following qualities:
1) Your main chart does not install any CRDs.
2) Your main chart installs CRDs, but it never installs resources of that kind as part of the release. In this case, CRDs can remain in `templates/` to be managed by Helm.
3) Neither option from above applies to you, but you do not need to facilitate automatically upgrading CRDs or providing a way for a user to cleanly delete CRDs via a second Helm release. In this case, the current Helm feature of having your CRDs placed in the `crds/` directory should work for you.

#### Directory Structure

```text
packages/
  <package>/
    package.yaml # A file that represents your package's overall configuration
    generated-changes/
      additional-charts/
        # Contains one directory per additional chart, keeping track of its dependencies and patches
        <additionalChart>/
          generated-changes/
            # Same as above, but no more additionalCharts
      dependencies/
        # Contains one directory per dependency.
        <dependency>
          dependency.yaml # The UpstreamConfiguration of a particular dependency
      exclude/
        # Files that were excluded from upstream verbatim. Follows the same directory structure as the chart
      overlay/
        # Files that were overlaid onto upstream verbatim. Follows the same directory structure as the chart
      patch/
        # Files that were patches from upstream. Follows the same directory structure as the chart and contains Unified Unix Diffs
    templates/
      # Contains any templates. Currently only used by CRDOptions
```

---

# Makefile

## Basic Commands

`make pull-scripts`: Pulls in the version of the `charts-build-scripts` indicated in scripts.

---

## Package Commands

| Command      | Action       | Options      |
|--------------|--------------|--------------|
| `make prepare` | - Pulls in your charts from upstream and creates a basic `generated-changes/` directory with your dependencies from upstream. <br> - Default: prepares every `Package` in your repository | Scope it by providing `PACKAGE=<packagePrefix>`, where `packagePrefix` can either be: <br> 1. the exact folder in which a `package.yaml` resides in `packages/` <br> 2. a directory that contains multiple directories with `package.yaml` files; in the latter case, all packages in that prefix will be prepared. <br> 3. *If you are working with a local chart with no dependencies, this command does nothing.* |
| `make patch` | Updates your `generated-changes/` to reflect the difference between upstream and the current working directory of your branch (note: this command should only be run after `make prepare`).| - Unlike `make prepare`, `PACKAGE=<packagePrefix>` must point to an exact folder in which a `package.yaml` resides in `packages/`. <br> - *If you are working with a local chart with no dependencies, this command does nothing.*|
| `make clean` | Cleans up all the working directories of charts to get your repository ready for a PR. | - Supports `PACKAGE=<packagePrefix>` as defined above. <br> - *If you are working with a local chart with no dependencies, this command does nothing.*|
| `make charts` | Runs `make prepare` and then exports your charts to `assets/` and `charts/` and generates or updates your `index.yaml`. |Supports `PACKAGE=<packagePrefix>` as defined above. |
| `make icons` | Downloads the Icon at `icon field` to `assets/logos`, this path will later be placed at `index.yaml`and `Chart.yaml` by `make charts` |Supports `PACKAGE=<packagePrefix>` as defined above. |

Please see [1-Developing](https://github.com/rancher/charts/wiki/1%E2%80%90Developing) for more information on how to use these commands in a normal developer workflow.

---

## Assets, Chart, and Index Commands

| Command      | Action       | Options      |
|--------------|--------------|--------------|
| `make index` | Reconstructs the `index.yaml` based on the existing charts. Used by `make charts` and `make validate` under the hood.||
| `make remove` | Removes the asset and chart associated with a provided chart version. |Performs the equivalent of an `rm -rf` on the provided `CHART=<chart>` and `VERSION=<version>` entries and runs `make index`.|
| `make zip` | Reconstruct archives in the `assets` directory based on the current contents in `charts` and update the `charts/` contents based on the packaged archive(s). | Can be scoped to specific charts via specifying `CHART={chart}` or `CHART={chart}/{version}`. Runs `make index` after reconstruction. |

Please see [1-Developing](https://github.com/rancher/charts/wiki/1%E2%80%90Developing) for more information on how to use these commands to modify released charts.

---

## CI Commands
| Command      | Action       | Options      |
|--------------|--------------|--------------|
| `make validate` | - Checks whether all generated assets used to serve a Helm repository (`charts/`, `assets/`, and `index.yaml`) are up-to-date. <br> - If `validate.url` and `validate.branch` are provided in the configuration.yaml, it will also ensure that any additional changes introduced only modify chart or package versions specified in the `release.yaml`; <br> - otherwise it will output the expected `release.yaml` based on assets it detected changes in. ||
| `make validate-release-charts` | Used by CI, run the necessary validations for a chart to be released. | - `--branch="release-v2.y" BRANCH="release-v2.y"` <br> - `--gh_token=****** GH_TOKEN=****` <br> - `--pr_number=1234 PR_NUMBER=1234` <br> - `--skip` |
| `make compare-index-files` | Compare the index.yaml between the git repository and charts.rancher.io after a release is done | |

Please see [4-Validation](https://github.com/rancher/charts/wiki/4%E2%80%90Validation) for more information on how CI is performed.

---

## Release Commands
| Command      | Action       | Options      |
|--------------|--------------|--------------|
| `make lifecycle-status` | Analyzes the state of the current branch, analyzes the state of the official development and production branches for the given branch version, saves everything to logs on `logs/` folder. | `BRANCH_VERSION="<2.x>" CHART="<some_chart>"` |
| `make release` | Execute the release script to release chart from the `dev-v2.*` to the `release-v2.*` branch by updating/inserting in the `index.yaml` and copy/pasting the assets/<target_chart> and charts/<target_chart> folders. | - `--branch-version="2.*" BRANCH_VERSION="2.*"`<br> - `--fork="<fork_URL>" FORK="<fokr_URL>"`<br> - `--chart="<chart_name>" CHART="<chart_name>"`<br>- `--version="<chart_version>" VERSION="<chart_version>"` <br>|

---

## Docs and Scripts Commands
| Command      | Action       | Options      |
|--------------|--------------|--------------|
| `make template` | Updates the current directory by applying the configuration.yaml on [upstream Go templates](https://github.com/rancher/charts-build-scripts/tree/master/templates/template) to pull in the most up-to-date docs, scripts, etc. from [rancher/charts-build-scripts](https://github.com/rancher/charts-build-scripts). | |

---

## Advanced Commands
| Command      | Action       | Options      |
|--------------|--------------|--------------|
| `make list` | Prints the list of all packages tracked in the current repository and recognized by the scripts. | `export PORCELAIN=1` allows you to specify that the output of this command should be script-friendly.|
| `make unzip` | Reconstructs all charts in the `charts` directory based on the current contents in `assets`. | Can be scoped to specific charts via specifying `ASSET=<asset>` or `ASSET=<asset}>/<chart>-<version>.tgz`. Runs `make index` after reconstruction. | 
| `make standardize` | Takes an arbitrary Helm repository (defined as any repository with a set of Helm charts under `charts/`) and standardizes it to the expected repository structure of these scripts.||
| `make clean-cache` | Deletes `.charts-build-scripts/.cache`. | - Only used if `export USE_CACHE=1` is set, which indicates that you are using the experimental caching feature introduced in v0.3.0 of the scripts. <br> - Please see [5-Experimental](https://github.com/rancher/charts/wiki/5%E2%80%90Experimental) for more information. |

---

# Validation

## Repository CI Validation

In order to provide a way for CI to ensure that the current state of a repository is valid and all necessary commits that produce generated changes have been run by developers, `make validate` runs a series of checks on a clean Git repository.

Specifically, the workflow used by `make validate` does the following:
1. Ensure Git is clean; if not, fail.
2. Run `make charts`; if Git is no longer clean, fail and leave behind the assets.
3. **Only if `validate.url` and `validate.branch` are provided in the `configuration.yaml`**, pull in the specified Git repository, standardize the repository, and check each asset:
   - For any assets that exist in upstream, check if it is modified or does not exist in local. If so, copy it over, unzip it, and fail.
   - For any assets that exist in local but not in upstream, check if it corresponds to an entry in the `release.yaml`; if not, fail.
4. Run `make unzip`; if Git is no longer clean, fail.

### What is the release yaml file

The `release.yaml` is only specified if `validate.url` and `validate.branch` are provided in the repository's `configuration.yaml`. It is created automatically if you run `make validate`, which will produce a list of assets that have been modified based on your upstream repository.

When a GitHub repository is provided for this repository to validate against, the scripts ensure that any changes introduced to the current repository make **no additions, modifications, or deletions** to the upstream repository's `charts/`, `assets/`, or `index.yaml`.

**However, if this were the case always, we would not be able to add charts or make modifications to existing charts!**

Therefore, to signal to the scripts that you are adding a new chart to upstream, making a modification to an existing chart, or removing a chart, you will need to specify the versions under `${CHART}`.

For example:

```yaml
<chart>:
- <version>
- <version>
- <version>
- ...
rancher-monitoring:
- 100.0.0+up16.6.0
rancher-monitoring-crd:
- 100.0.0+up16.6.0
fleet:
- 100.0.0+up0.3.6
fleet-agent:
- 100.0.0+up0.3.6
fleet-crd:
- 100.0.0+up0.3.6
longhorn:
- 100.0.0+up1.1.2
- 100.0.0+up1.2.0
longhorn-crd:
- 100.0.0+up1.1.2
- 100.0.0+up1.2.0
```

### Modifying Chart Versions That Exist In Upstream

One of the caveats with using the `release.yaml` is that **renames are not supported** (e.g. you cannot remove and replace a chart in a single step).

As a result, if you attempt to modify a version of a chart that already exists in upstream, **both the old version and the new version must exist in the release.yaml for CI to pass**. Once the changes have been merged, you can later remove the old version from the release.yaml (usually as part of a release process).

To give a concrete example of such a scenario, let's say that you have currently committed `my-chart` version `0.1.2-rc3`. You then take the following steps:
1. You modify the `package.yaml` to point at a new upstream URL that points to `0.1.2-rc4` and resolve any conflicts with the patch files under `packages/my-chart-package/generated-changes`
2. You run `CHART=my-chart VERSION=0.1.2-rc3 make remove` to delete the older version of the chart
3. You run `make charts` to produce the new assets and charts for `my-chart` version `0.1.2-rc4`.
4. You modify the release.yaml to **replace** `my-chart[0] = 0.1.2-rc3` with `my-chart[0] = 0.1.2-rc4`.
5. You make a PR to your repository.

In this case, CI will fail since you are attempting to remove `0.1.2-rc3` but it is not tracked in the `release.yaml`.

Therefore, the correct resolution would be to leave your `release.yaml` as:

```yaml
...
my-chart:
- 0.1.2-rc3
- 0.1.2-rc4
...
```

That way, both the removal of `0.1.2-rc3` and the addition of `0.1.2-rc4` are accepted. Later, you can remove `0.1.2-rc3` once the PR has been committed.

--- 

## Image Reference Validation (lint-images) 

Pull requests that add or modify charts are automatically validated by `charts-build-scripts lint-images`, which replaced the previous manual validation comment workflow.

### Why it matters

`rancher-images.txt` is generated at release time by statically scanning `values.yaml` files. The scanner only captures an image when `repository` and `tag` are **sibling keys in the same YAML map**. If the tag is missing or misplaced:
- **Online installs:** pods crash with `ImagePullBackOff`
- **Airgap installs:** the image is silently excluded from `rancher-images.txt` at release time — there is no recovery path without going back online

### What is enforced

Three rules are checked on every image block in PR-changed chart assets:                                                                 
| Scenario | Result |
| --- | --- |
| repository present, tag missing / empty / null | Blocked (`orphan_repository`) | 
| repository present, valid tag, but repository is not rancher/* | Blocked (`wrong_namespace`) | 
| repository present, valid tag, repository is rancher/* | Pass | 

No exceptions. A Helm template fallback such as `appVersion` does not count as a tag.

#### Scope

Only `.tgz` assets added or modified by the current PR are scanned — not the full repository.

#### Running locally

Before opening a PR you can validate a specific asset:

```bash
charts-build-scripts lint-images --tgz assets/<chart>/<chart-version>.tgz
```

#### The `enabled: false` anti-pattern

Do not add image references to `values.yaml` behind a disabled feature gate without a real tag. If the tag is absent at release time the image never enters `rancher-images.txt`, and airgap customers who later enable the feature will find it was never mirrored.

**Rule:** only add image references to `values.yaml` when the feature is ready to ship with a real tag.

For full implementation details see [`[charts-build-scripts/docs/lint-images.md](https://github.com/rancher/charts/wiki/charts-build-scripts/docs/lint-images.md)`](../charts-build-scripts/docs/lint-images.md).

---

# Experimental

## Caching

If you specify `export USE_CACHE=1` before running the scripts, a cache will be used that is located at `.charts-build-scripts/.cache`. This cache is only used on `make prepare`, `make patch`, and `make charts`; it is intentionally disabled on `make validate`.

This cache will be used to store references to anything that is pulled into the scripts (e.g. anything defined via `UpstreamOptions`, such as your upstream charts). If used, the speed of the above three commands may dramatically increase since it is no longer relying on making a network call to pull in your charts from the given cached upstream.

However, currently caching is only implemented for `UpstreamOptions` that point to a GitHub Repository at a particular commit, since that is an immutable reference (e.g. any amends to that commit would result in a brand-new commit hash).

If you would like to clean up your cache, either delete the `.charts-build-scripts/.cache` directory or run `make clean-cache`.

### Using Manifest Upstreams Instead of Helm Charts

If your package.yaml points to an upstream that does not declare a Chart.yaml, the default behavior of the scripts is as follows:
1) Move all YAML files to `templates`
2) Create a dummy, hard-coded `Chart.yaml`:

```yaml
apiVersion: v2
appVersion: 0.1.0
description: A Helm chart for Kubernetes
name: my-helm-chart
type: application
version: 0.1.0
```

This will be applied on the upstream chart before applying `make patch`, which means that the `generated-changes/patch/Chart.yaml.patch` represents changes you introduce on top of this dummy, hard-coded `Chart.yaml`. As a result, you can proceed to make changes such as adding dependencies, adding annotations, etc.

Note: This feature is marked as experimental since it's unclear if there are any additional requirements necessary to support edge cases around pulling upstream manifests. Please open up an issue on [https://github.com/rancher/charts-build-scripts](https://github.com/rancher/charts-build-scripts) if you have any suggestions!

### Performing only local or upstream validation

In order to make it easier to debug issues related to a failure in `make validate`, two command-line flags were introduced.

If you would like to perform local validation only (e.g. checking if `make charts` produces no changes), you can run `./bin/charts-build-scripts validate --local`.

If you would like to perform remote validation only (e.g. checking if all differences between your current repository and an upstream repository are tracked in the `release.yaml`), you can run `./bin/charts-build-scripts validate --upstream`.

Note: These options have **not** been exposed as environment variables since an average consumer of the scripts should rarely, if at all, have any reason for using these options.