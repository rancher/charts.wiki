## Issues

All issues must be created in the [`rancher/rancher`](https://github.com/rancher/rancher) repository.

## Branches

- `dev-2.X` branches contain charts that are under active development, to be released in an upcoming Rancher release.
- `release-v2.X` branches contain charts that have already been developed, tested, and released on an existing Rancher release.

### Workflow

Generally speaking, this is the default workflow on the repository:

```mermaid

flowchart LR;
  subgraph BigBox[Workflow]
    direction TB
    subgraph A[Chart owners]
        direction LR
        A1[Develop on dev-v2.* branch] --- A2[Raise PR && merge] ---  A3[Ask for a QA sign-off]
    end
    subgraph B[Release Team]
        direction LR
        B1[Open a Release PR from dev to release branch] --- B2[Validations] --- B3[Communication to the company]
    end
    A --> B
  end

```