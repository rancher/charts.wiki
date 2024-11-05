There is an automatic chart bump feature available to each chart owner who may want to use it. 

The `auto-chart-bump` will: 
1. Check the upstream chart repository for new updates. 
2. Fetch and Pull the changes to the rancher/charts repository.
3. Calculate the proper versioning standard on a new version to bump the chart. 
4. Create a PR targeting the proper dev-v2.X branch.

The goal is to avoid any manual changes in the development branches by the chart owners.
This way, they will have to handle only one upstream chart repository. 

The feature is currently under testing for the `rancher-cis-benchmark` chart coming from the [rancher-cis-operator upstream repository](https://github.com/rancher/cis-operator/tree/main)

--- 

### Process details

The current auto chart bump can be understood as an automation of the default manual chart bump process,
with the addition of an extra step that is to calculate the next version according to the repository versioning rules:

```mermaid

flowchart LR;
    A[make prepare] --> B[Calculate New Version] --> C[make patch] --> D[make clean] --> E[make chart]

```

---

### Standards

To use this feature, there are 2 defined standards the chart owner must adhere to:
1. the `packages` folder and the `package.yaml file`.
2. the upstream repository sub-directories.

#### packages standard

For reference, see the following commits:
- https://github.com/rancher/charts/pull/4685/commits/fecb596180539540fc13bb6af76c66fb9dd553d2
- https://github.com/rancher/charts/pull/4685/commits/1700a3b37160086ea4964675286986249bafac5e

The `packages/<chart>` folder must only contain the `package.yaml` file.

The `package.yaml` file must follow this standard:

```(yaml)
auto: true
url: https://github.com/<chart_git_repo_url>.git
chartRepoBranch: <git_release_branch>
subdirectory: <chart_folder_on_upstream_repository>
additionalCharts:
  - workingDir: <chart_crd_folder_on_upstream_repository>
    upstreamOptions:
      url: https://github.com/<chart_CRD_git_repo_url>.git
      chartRepoBranch: <git_release_branch>
      subdirectory: <chart_subddir_crd_folder_on_upstream_repository>
    crdOptions:
      templateDirectory: <arbitrary_name_for_crd_template_dir>
      crdDirectory: <arbitrary_name_for_crd_template_dir>
      addCRDValidationToMainChart: true
```