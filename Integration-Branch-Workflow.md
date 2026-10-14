# Integration Branch Process

We use a feature-specific integration branch to bring together reviewed work and complete acceptance testing before merging to `master`. This supports continuous delivery by keeping `master` deployable.

Previously, developers opened PRs directly against `master`. After code review and merge, QA performed acceptance testing on Tokamak, which always runs `master`. Acceptance testing now happens on **Plasma**, against the feature's integration branch, while the feature is still in PR state and has not merged to `master`.

## Workflow

**NOTE: This workflow is to be followed for ALL work.  Bug fixes, multi task features and single task features**

1. **Create an integration branch from `master`.** (see [Feature Integration Branches
 docs](https://github.com/Simon-Initiative/oli-torus/blob/8d77a44407ddbee7992f23feac000554ca1d0950/guides/process/deployment.md) for more info about naming conventions). The developer creates a dedicated integration branch for the feature.
2. **Open the initial implementation PR against the integration branch.** Create a working branch for the implementation and set the PR's base to the feature's integration branch.
3. **Review and merge the PR.** Another developer reviews the work. Address review feedback, obtain approval, and merge the PR into the integration branch.
4. **Repeat as needed.** Additional implementation PRs target the same integration branch. Each goes through developer review before merging. Every feature has at least one reviewed implementation PR; there is no limit on subsequent PRs.
5. **Declare the feature code complete and prepare acceptance testing.** Once all implementation PRs have landed, open or update the integration branch's PR against `master`. Keep this PR open while testing. The integration branch deploys to Plasma automatically. Make clear to QA which feature, branch, and revision are being tested.
6. **Perform acceptance testing on Plasma.** QA tests the complete feature. If changes are needed, submit fix PRs against the integration branch, have another developer review them, and merge them there. Once the updated integration branch automatically deploys to Plasma, repeat acceptance testing.
7. **Merge the integration branch into `master` after acceptance passes.** The integration-to-`master` PR delivers the reviewed, accepted feature to `master`. If the feature changes after acceptance, test the updated version before merging.

## Process Diagram

```mermaid
flowchart TD
    A[Create feature integration branch from master]
    B[Open implementation PR against integration branch]
    C[Another developer reviews PR]
    D{Approved?}
    E[Address review feedback]
    F[Merge PR into integration branch]
    G{All implementation PRs merged<br/>and feature code complete?}
    H[Open or update integration PR against master<br/>Keep PR open]
    J[QA performs acceptance testing on Plasma]
    K{Acceptance passed?}
    L[Open fix PR against integration branch]
    M[Merge accepted integration branch into master]

    A --> B --> C --> D
    D -->|No| E --> C
    D -->|Yes| F --> G
    G -->|No: more implementation PRs| B
    G -->|Yes| H --> J --> K
    K -->|No| L --> C
    K -->|Yes| M
```

## One Process for Every Feature

**Even a feature with a single implementation PR must use an integration branch.**
The implementation PR targets the integration branch, and the integration branch targets `master` only through its own PR. Acceptance testing on Plasma must pass before that integration PR merges.

Using this same process for every feature gives us one clear acceptance-testing target and one consistent set of CI/CD settings. Tokamak continues to run `master`; acceptance testing on Plasma is the gate before a feature reaches it.
