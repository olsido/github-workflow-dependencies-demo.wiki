# Use Case

Nesting reusable workflows helps in creating a multi-level workflow hierarchy, making complex workflows more manageable. This is particularly useful for large projects with multiple interdependent tasks, where breaking down the workflow into smaller, reusable components can simplify the overall process.

# Implementation

## Caller Workflow (.github/workflows/nesting-reusable-workflows–caller-workflow.yml)

```yaml
name: Nesting Reusable Workflows - Caller Workflow  # Name of the caller workflow

on:
  workflow_dispatch:  # This workflow is triggered manually

jobs:
  before-called-workflow-1:  # Job to run before calling the first called workflow
    runs-on: ubuntu-latest  # Use the latest Ubuntu runner
    steps:
      - name: Echo before calling Called Workflow 1  # Step to echo a message before calling the first called workflow
        run: echo "This is the caller workflow, before calling Called Workflow 1."  # Command to run

  call-called-workflow-1:  # Job to call the first called workflow
    needs: before-called-workflow-1  # This job depends on the successful completion of the previous job
    uses: ./.github/workflows/nesting-reusable-workflows--called-workflow-1.yml  # Call the first called workflow

  after-called-workflow-1:  # Job to run after calling the first called workflow
    needs: call-called-workflow-1  # This job depends on the successful completion of the called workflow
    runs-on: ubuntu-latest  # Use the latest Ubuntu runner
    steps:
      - name: Echo after calling Called Workflow 1  # Step to echo a message after calling the first called workflow
        run: echo "This is the caller workflow, after calling Called Workflow 1."  # Command to run
```
[View on Gist](https://gist.github.com/olsido/52e0b47caea4ce525a5df7b6cde7c81e)&nbsp; &nbsp; &nbsp; &nbsp;[View in this repo](https://github.com/olsido/github-workflow-dependencies-demo/blob/develop/.github/workflows/5-nesting-reusable-workflows--caller-workflow.yml)

## Called Workflow 1 (.github/workflows/nesting-reusable-workflows–called-workflow-1.yml)

```yaml
name: Nesting Reusable Workflows - Called Workflow 1  # Name of the first called workflow

on:
  workflow_call:  # This workflow is designed to be called by another workflow

jobs:
  before-called-workflow-2:  # Job to run before calling the second called workflow
    runs-on: ubuntu-latest  # Use the latest Ubuntu runner
    steps:
      - name: Echo before calling Called Workflow 2  # Step to echo a message before calling the second called workflow
        run: echo "This is Called Workflow 1, before calling Called Workflow 2."  # Command to run

  call-called-workflow-2:  # Job to call the second called workflow
    needs: before-called-workflow-2  # This job depends on the successful completion of the previous job
    uses: ./.github/workflows/nesting-reusable-workflows--called-workflow-2.yml  # Call the second called workflow

  after-called-workflow-2:  # Job to run after calling the second called workflow
    needs: call-called-workflow-2  # This job depends on the successful completion of the called workflow
    runs-on: ubuntu-latest  # Use the latest Ubuntu runner
    steps:
      - name: Echo after calling Called Workflow 2  # Step to echo a message after calling the second called workflow
        run: echo "This is Called Workflow 1, after calling Called Workflow 2."  # Command to run
```
[View on Gist](https://gist.github.com/olsido/52e0b47caea4ce525a5df7b6cde7c81e)&nbsp; &nbsp; &nbsp; &nbsp;[View in this repo](https://github.com/olsido/github-workflow-dependencies-demo/blob/develop/.github/workflows/5-nesting-reusable-workflows--called-workflow-1.yml)

## Called Workflow 2 (.github/workflows/nesting-reusable-workflows–called-workflow-2.yml)

```yaml
name: Nesting Reusable Workflows - Called Workflow 2  # Name of the second called workflow

on:
  workflow_call:  # This workflow is designed to be called by another workflow

jobs:
  before-called-workflow-3:  # Job to run before calling the third called workflow
    runs-on: ubuntu-latest  # Use the latest Ubuntu runner
    steps:
      - name: Echo before calling Called Workflow 3  # Step to echo a message before calling the third called workflow
        run: echo "This is Called Workflow 2, before calling Called Workflow 3."  # Command to run

  call-called-workflow-3:  # Job to call the third called workflow
    needs: before-called-workflow-3  # This job depends on the successful completion of the previous job
    uses: ./.github/workflows/nesting-reusable-workflows--called-workflow-3.yml  # Call the third called workflow

  after-called-workflow-3:  # Job to run after calling the third called workflow
    needs: call-called-workflow-3  # This job depends on the successful completion of the called workflow
    runs-on: ubuntu-latest  # Use the latest Ubuntu runner
    steps:
      - name: Echo after calling Called Workflow 3  # Step to echo a message after calling the third called workflow
        run: echo "This is Called Workflow 2, after calling Called Workflow 3."  # Command to run
```
[View on Gist](https://gist.github.com/olsido/52e0b47caea4ce525a5df7b6cde7c81e)&nbsp; &nbsp; &nbsp; &nbsp;[View in this repo](https://github.com/olsido/github-workflow-dependencies-demo/blob/develop/.github/workflows/5-nesting-reusable-workflows--called-workflow-2.yml)

## Called Workflow 3 (.github/workflows/nesting-reusable-workflows–called-workflow-3.yml)

```yaml
name: Nesting Reusable Workflows - Called Workflow 3  # Name of the third called workflow

on:
  workflow_call:  # This workflow is designed to be called by another workflow

jobs:
  echo-from-called-3:  # Job to run in this workflow
    runs-on: ubuntu-latest  # Use the latest Ubuntu runner
    steps:
      - name: Echo from Called Workflow 3  # Step to echo a message from the third called workflow
        run: echo "This is Called Workflow 3."  # Command to run
```
[View on Gist](https://gist.github.com/olsido/52e0b47caea4ce525a5df7b6cde7c81e)&nbsp; &nbsp; &nbsp; &nbsp;[View in this repo](https://github.com/olsido/github-workflow-dependencies-demo/blob/develop/.github/workflows/5-nesting-reusable-workflows--called-workflow-3.yml)

This setup demonstrates how one workflow can call another, which in turn calls yet another. This hierarchical approach helps in organizing complex workflows into smaller, manageable pieces, promoting modularity and reusability. Each workflow can focus on a specific task, and changes to one workflow are automatically propagated through the chain.