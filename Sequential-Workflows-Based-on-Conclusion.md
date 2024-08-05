# Use Case

Running workflows based on the conclusion of another workflow allows you to handle success and failure scenarios differently. This is useful for implementing conditional workflows where the actions to be taken depend on the outcome of previous steps.

# Implementation

## Success Workflow (.github/workflows/sequential-workflows-based-on-conclusion–success.yml)

This workflow completes successfully (exit code 0).

```yaml
name: Sequential Workflows - Success  # Name of the workflow

on:
  workflow_dispatch:  # This workflow is triggered manually

jobs:
  success-job:  # Job to run in this workflow
    runs-on: ubuntu-latest  # Use the latest Ubuntu runner
    steps:
      - name: Success Job  # Step to run in this job
        run: |
          echo "This workflow will succeed"  # Command to run
          exit 0  # Exit with a success code (0)
```
[View on Gist](https://gist.github.com/olsido/13403844c18ed9e036ad09e113698429)&nbsp; &nbsp; &nbsp; &nbsp;[View in this repo](https://github.com/olsido/github-workflow-dependencies-demo/blob/develop/.github/workflows/8-sequential-workflows-based-on-conclusion–success.yml)

## Failure Workflow (.github/workflows/sequential-workflows-based-on-conclusion–failure.yml)

This workflow completes with a failure (exit code 1).

```yaml
name: Sequential Workflows - Failure  # Name of the workflow

on:
  workflow_dispatch:  # This workflow is triggered manually

jobs:
  failure-job:  # Job to run in this workflow
    runs-on: ubuntu-latest  # Use the latest Ubuntu runner
    steps:
      - name: Failure Job  # Step to run in this job
        run: |
          echo "This workflow will fail"  # Command to run
          exit 1  # Exit with a failure code (1)
```
[View on Gist](https://gist.github.com/olsido/13403844c18ed9e036ad09e113698429)&nbsp; &nbsp; &nbsp; &nbsp;[View in this repo](https://github.com/olsido/github-workflow-dependencies-demo/blob/develop/.github/workflows/8-sequential-workflows-based-on-conclusion--failure.yml)

## Final Workflow (.github/workflows/sequential-workflows-based-on-conclusion–final.yml)

This workflow performs different actions depending on whether the previous workflow completed successfully or with a failure.

```yaml
name: Sequential Workflows - Final  # Name of the workflow

on:
  workflow_run:  # This workflow is triggered by the completion of other workflows
    workflows: 
      - "Sequential Workflows - Success"  # List of workflows that can trigger this workflow
      - "Sequential Workflows - Failure"  
    types: [completed]  # Trigger on completion of the specified workflows

jobs:
  on-success:  # Job to run if the previous workflow succeeded
    runs-on: ubuntu-latest  # Use the latest Ubuntu runner
    if: ${{ github.event.workflow_run.conclusion == 'success' }}  # Condition to check if the previous workflow was successful
    steps:
      - name: Success Job Step  # Step to run in this job
        run: echo "The previous workflow succeeded, so this job will run."  # Command to run if the previous workflow succeeded

  on-failure:  # Job to run if the previous workflow failed
    runs-on: ubuntu-latest  # Use the latest Ubuntu runner
    if: ${{ github.event.workflow_run.conclusion == 'failure' }}  # Condition to check if the previous workflow failed
    steps:
      - name: Failure Job Step  # Step to run in this job
        run: echo "The previous workflow failed, so this job will run."  # Command to run if the previous workflow failed
```
[View on Gist](https://gist.github.com/olsido/13403844c18ed9e036ad09e113698429)&nbsp; &nbsp; &nbsp; &nbsp;[View in this repo](https://github.com/olsido/github-workflow-dependencies-demo/blob/develop/.github/workflows/8-sequential-workflows-based-on-conclusion--final.yml)

This setup allows you to handle different scenarios based on the outcome of previous workflows. The final workflow checks the conclusion of the previous workflows and runs different jobs based on whether they succeeded or failed.