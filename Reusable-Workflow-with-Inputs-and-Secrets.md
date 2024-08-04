# Use Case

Passing inputs and secrets to reusable workflows allows for greater flexibility and security. This is essential for workflows that need to handle sensitive data, like API keys or passwords, and for workflows that need to adapt to different parameters depending on the context in which they are run.

To create a repository secret, navigate to “Settings” in the top menu, then go to “Secrets and variables” > “Actions,” and click the “New repository secret” button.

# Implementation

## Parent Workflow (.github/workflows/3-reusable-workflow-with-inputs-and-secrets–parent-workflow.yml)

```yaml
name: Reusable Workflow with Inputs and Secrets - Parent Workflow  # The name of the parent workflow for identification

on:
  workflow_dispatch:  # Specifies that this workflow is triggered manually
    inputs:  # Inputs for the workflow
      example-input:  # Define an input named 'example-input'
        description: 'An example input'  # Description of the input
        required: true  # Indicates that this input is required
        default: 'Hello, World!'  # Default value for the input

jobs:
  before-child-workflow:  # Job that runs before the child workflow
    runs-on: ubuntu-latest  # Runs on the latest version of an Ubuntu runner
    steps:
      - name: Echo before calling Child  # Step name describing the action
        run: echo "This is the parent workflow, before calling the child workflow."  # Command to echo a message

  child-workflow:  # Job that calls the child workflow
    needs: before-child-workflow  # This job depends on the completion of 'before-child-workflow'
    uses: ./.github/workflows/reusable-workflow-with-inputs-and-secrets--child-workflow.yml  # Path to the child workflow
    with:  # Inputs to pass to the child workflow
      example-input: ${{ github.event.inputs.example-input }}  # Pass the 'example-input' from the parent workflow
    secrets:  # Secrets to pass to the child workflow
      example-secret: ${{ secrets.EXAMPLE_SECRET }}  # Pass the secret named 'EXAMPLE_SECRET' to the child workflow

  after-child-workflow:  # Job that runs after the child workflow
    needs: child-workflow  # This job depends on the completion of 'child-workflow'
    runs-on: ubuntu-latest  # Runs on the latest version of an Ubuntu runner
    steps:
      - name: Echo after calling Child  # Step name describing the action
        run: echo "This is the parent workflow, after the child workflow has completed."  # Command to echo a message
```
[View on Gist](https://gist.github.com/olsido/d7d041f2f561c0141626c767d865342c)&nbsp; &nbsp; &nbsp; &nbsp;[View in this repo](https://github.com/olsido/github-workflow-dependencies-demo/blob/develop/.github/workflows/3-reusable-workflow-with-inputs-and-secrets--parent-workflow.yml)

## Child Workflow (.github/workflows/reusable-workflow-with-inputs-and-secrets–child-workflow.yml)

```yaml
name: Reusable Workflow with Inputs and Secrets - Child Workflow  # The name of the child workflow for identification

on:
  workflow_call:  # Specifies that this workflow can be called by another workflow
    inputs:  # Define inputs for the workflow
      example-input:  # Define an input named 'example-input'
        description: 'An example input'  # Description of the input
        required: true  # Indicates that this input is required
        type: string  # The type of the input is a string
    secrets:  # Define secrets for the workflow
      example-secret:  # Define a secret named 'example-secret'
        description: 'An example secret'  # Description of the secret
        required: true  # Indicates that this secret is required

jobs:
  echo-from-child:  # The job that will run in this workflow
    runs-on: ubuntu-latest  # Runs on the latest version of an Ubuntu runner
    steps:
      - name: Echo from Child  # Step name describing the action
        run: echo "This is the child workflow. Input - ${{ inputs.example-input }}."  # Command to echo a message with the input value

      - name: Verify Secret  # Step name for verifying the secret
        run: |  # Multi-line command to verify the secret
          if [ "${{ secrets.example-secret }}" == "1234567" ]; then  # Check if the secret is equal to '1234567'
            echo "The secret is correct."  # Output message if the secret is correct
          else
            echo "The secret is incorrect."  # Output message if the secret is incorrect
          fi
```
[View on Gist](https://gist.github.com/olsido/d7d041f2f561c0141626c767d865342c)&nbsp; &nbsp; &nbsp; &nbsp;[View in this repo](https://github.com/olsido/github-workflow-dependencies-demo/blob/develop/.github/workflows/3-reusable-workflow-with-inputs-and-secrets--child-workflow.yml)

In this scenario, the parent workflow passes an input and a secret to the reusable workflow. The reusable workflow then uses these values in its steps. This approach ensures that sensitive data is handled securely and workflows are adaptable to different contexts. It also allows for parameterized workflows, where different inputs can lead to different behaviour or outputs.