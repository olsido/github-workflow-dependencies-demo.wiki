# Use Case

Manual workflows are essential for tasks that need to be triggered on-demand, such as periodic cleanups or ad-hoc testing. They give developers the flexibility to run workflows whenever necessary, without being tied to specific events like pushes or pull requests.

# Implementation

## Manual Workflow (.github/workflows/1-manual-workflow-example.yml)

To use manual workflows, you need to use the **workflow_dispatch** event.

Here is a simple example of a manual workflow:

```yaml
name: Manual Workflow Example  # The name of the workflow, which is used for identification

on:
  workflow_dispatch:  # This specifies that the workflow can be manually triggered

jobs:
  echo:  # The job identifier, which can be referenced by other jobs
    runs-on: ubuntu-latest  # This job will run on the latest version of an Ubuntu runner

    steps:
      - name: Echo a message  # The name of the step, which describes what the step does
        run: echo "This is a manually triggered workflow!"  # The shell command to execute, which echoes a message to the console
```

[View on Gist](https://gist.github.com/olsido/1b1dda3cb84e47f25e0abfdbc994cfed)&nbsp; &nbsp; &nbsp; &nbsp;[View in this repo](https://github.com/olsido/github-workflow-dependencies-demo/blob/develop/.github/workflows/1-manual-workflow-example.yml)

In this example, the workflow is triggered manually via the GitHub UI:

1. Navigate to the “Actions” tab.
2. On the left, select your workflow.
3. Since you used the **workflow_dispatch** event, you will see a blue with the message “This workflow has a **workflow_dispatch** even trigger” on it.
4. Click on “Run workflow,” select the branch you want to run it on, and then click “Run workflow.”
5. You will see your workflow running and then finishing with a green check mark.