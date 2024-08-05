# Use Case

Composite actions allow you to group multiple steps into a single action, simplifying your workflow files. This is useful for encapsulating common sequences of steps that are repeated across multiple workflows, reducing redundancy and making workflows easier to maintain.

# Implementation

## Composite Action Definition (.github/actions/composite-action–definition/action.yml)

Please note that composite action definitions are metadata files, not workflows, and are therefore not placed in the “workflows” directory. Instead, they are typically found in the “actions” directory or another specified location. In our case, the composite action is defined in **.github/actions/composite-action–definition/action.yml**.

```yaml
name: "Composite Action"  # Name of the composite action
description: "A simple composite action example"  # Description of the composite action
inputs:
  example-input:  # Define an input parameter for the composite action
    description: "An example input"  # Description of the input parameter
    required: true  # Indicate that this input parameter is required
outputs:
  example-output:  # Define an output parameter for the composite action
    description: "An example output"  # Description of the output parameter
    value: ${{ steps.set-output.outputs.example-output }}  # Set the value of the output parameter from the output of a step
runs:
  using: "composite"  # Specify that this is a composite action
  steps:
    - name: Step 1 - Echo the input  # Step to echo the input parameter
      run: echo "Input is - ${{ inputs.example-input }}"  # Command to echo the input parameter
      shell: bash  # Specify the shell to use for the command

    - name: Step 2 - Set the output  # Step to set the output parameter
      id: set-output  # ID for the step, used to reference its outputs
      run: echo "example-output=Hello from the composite action" >> $GITHUB_OUTPUT  # Command to set the output parameter
      shell: bash  # Specify the shell to use for the command
```
[View on Gist](https://gist.github.com/olsido/7cbeb5e2532d364c4b7ef18858537e56)&nbsp; &nbsp; &nbsp; &nbsp;[View in this repo](https://github.com/olsido/github-workflow-dependencies-demo/blob/develop/.github/actions/6-composite-action--definition/action.yml)

## Workflow Using Composite Action (.github/workflows/composite-action–caller.yml)

```yaml
name: 6 - Composite Action Example  # Name of the workflow

on:
  workflow_dispatch:  # This workflow can be triggered manually

jobs:
  use-composite-action:
    runs-on: ubuntu-latest  # The job will run on the latest version of Ubuntu
    steps:
      - name: Checkout Repository  # Step to check out the repository
        uses: actions/checkout@v4  # Use the checkout action from the GitHub Actions marketplace

      - name: Echo before invoking Composite Action  # Step to echo a message before invoking the composite action
        run: echo "About to invoke the composite action"  # Command to echo the message

      - name: Run Composite Action  # Step to run the composite action
        id: composite-action  # ID for the step, used to reference its outputs
        uses: ./.github/actions/composite-action--definition  # Specify the path to the composite action definition
        with:
          example-input: "This is an example input"  # Provide an input value for the composite action

      - name: Echo the output from the composite action  # Step to echo the output from the composite action
        run: echo "Output from composite action - ${{ steps.composite-action.outputs.example-output }}"  # Command to echo the output
```
[View on Gist](https://gist.github.com/olsido/7cbeb5e2532d364c4b7ef18858537e56)&nbsp; &nbsp; &nbsp; &nbsp;[View in this repo](https://github.com/olsido/github-workflow-dependencies-demo/blob/develop/.github/workflows/6-composite-action--caller.yml)

Composite actions encapsulate multiple steps into a single reusable unit. In this example, the composite action takes an input, performs some operations, and sets an output, simplifying the main workflow file. This approach reduces redundancy and makes it easier to maintain and update common sequences of steps.