# Lab: Deploy a Sample Application to AWS Lambda Using GitHub Actions

## 1. Lab overview

In this lab, you will create a small Python application, store it in GitHub, and configure GitHub Actions to deploy it to AWS Lambda whenever code is pushed to the `main` branch.

**Deployment approach:** GitHub Actions authenticates to AWS using an IAM user's access key and secret access key stored as encrypted GitHub repository secrets. This is simpler for a beginner lab, but the credentials are long-lived and must be protected carefully.

### What you will build

- A Python AWS Lambda function that returns a JSON response.
- A GitHub repository containing the application and workflow.
- An AWS Lambda execution role used by the function at runtime.
- A dedicated IAM user whose access keys are stored as GitHub repository secrets.
- A GitHub Actions workflow that packages and deploys the function.

### Architecture

```text
Developer
   |
   | git push to main
   v
GitHub repository
   |
   v
GitHub Actions workflow
   |
   | IAM access key and secret
   v
AWS IAM user with scoped permissions
   |
   | lambda:UpdateFunctionCode
   v
AWS Lambda function
   |
   v
JSON response
```

## 2. Prerequisites

You need:

- An AWS account with permission to create IAM users, IAM policies, IAM roles, and Lambda functions.
- A GitHub account and a repository where you can configure Actions.
- Git installed locally.
- Python 3.12 installed locally (for local testing).
- AWS CLI v2 installed and configured for the initial AWS setup.
- Basic familiarity with Python, Git, IAM, and GitHub Actions.

> **Important:** Use a non-production AWS account for this exercise. AWS may charge for resources, although this small example should generally remain within low usage levels. Review the AWS Free Tier and pricing applicable to your account.

## 3. Create the sample application

Create a project folder with this structure:

```text
aws-lambda-github-actions/
├── app.py
├── requirements.txt
├── tests/
│   └── test_app.py
└── .github/
    └── workflows/
        └── deploy-lambda.yml
```

### 3.1 Create `app.py`

The Lambda handler accepts an event and context, then returns a JSON response.

```python
import json


def lambda_handler(event, context):
    name = "Developer"

    if isinstance(event, dict):
        name = event.get("name", name)

    response = {
        "message": f"Hello, {name}! Deployed with GitHub Actions.",
        "status": "success"
    }

    return {
        "statusCode": 200,
        "headers": {
            "Content-Type": "application/json"
        },
        "body": json.dumps(response)
    }
```

### 3.2 Create `requirements.txt`

This sample uses only the Python standard library, so no third-party dependencies are required.

```text
# No external dependencies required
```

### 3.3 Create `tests/test_app.py`

```python
import json
import unittest

from app import lambda_handler


class LambdaHandlerTests(unittest.TestCase):

    def test_default_name(self):
        result = lambda_handler({}, None)

        self.assertEqual(result["statusCode"], 200)
        body = json.loads(result["body"])
        self.assertIn("Developer", body["message"])

    def test_custom_name(self):
        result = lambda_handler({"name": "Akshay"}, None)

        body = json.loads(result["body"])
        self.assertIn("Akshay", body["message"])


if __name__ == "__main__":
    unittest.main()
```

### 3.4 Test locally

From the project root, run:

```bash
python -m unittest discover -s tests -v
```

Both tests should pass before you continue.

## 4. Create the Lambda execution role

The Lambda execution role is assumed by the Lambda service when your function runs. It is different from the deployment role used by GitHub Actions.

1. Sign in to the AWS Management Console.
2. Open **IAM → Roles → Create role**.
3. Select **AWS service** as the trusted entity type.
4. Select **Lambda** as the use case.
5. Attach the AWS managed policy **AWSLambdaBasicExecutionRole**.
6. Name the role `github-actions-lambda-execution-role`.
7. Create the role and copy its ARN.

The role ARN will look similar to:

```text
arn:aws:iam::123456789012:role/github-actions-lambda-execution-role
```

This role allows the function to write logs to Amazon CloudWatch Logs. Do not use this role as the GitHub Actions deployment role.

## 5. Create the Lambda function

1. Open **AWS Lambda → Functions → Create function**.
2. Select **Author from scratch**.
3. Enter the function name: `github-actions-demo`.
4. Select **Python 3.12** as the runtime.
5. Select **x86_64** as the architecture.
6. Under **Permissions**, choose **Use an existing role**.
7. Select `github-actions-lambda-execution-role`.
8. Create the function.

Open the function and note its ARN. The ARN will look similar to:

```text
arn:aws:lambda:REGION:ACCOUNT_ID:function:github-actions-demo
```

The workflow will use the function name and AWS region to deploy new code.

## 6. Create an IAM user for GitHub Actions

For this beginner lab, GitHub Actions will authenticate to AWS using an IAM user's access key and secret access key. The IAM user is used by the deployment workflow; it is separate from the Lambda execution role.

> **Security warning:** Access keys are long-lived credentials. Use a dedicated IAM user only for this lab, grant the minimum permissions required, never commit credentials to your repository, and delete or deactivate the access key when the lab is complete. For production workloads, prefer OIDC with temporary credentials.

### 6.1 Create a deployment policy

1. Open **AWS Console → IAM → Policies → Create policy**.
2. Select the JSON editor.
3. Paste the policy below.
4. Replace `REGION` and `ACCOUNT_ID` with your AWS region and account ID.
5. Create the policy with the name `GitHubActionsLambdaDeployPolicy`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UpdateSpecificLambdaFunction",
      "Effect": "Allow",
      "Action": [
        "lambda:UpdateFunctionCode",
        "lambda:GetFunction",
        "lambda:GetFunctionConfiguration"
      ],
      "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:github-actions-demo"
    }
  ]
}
```

This policy allows the workflow to update and inspect only the Lambda function used in this lab. If your workflow also changes Lambda configuration, additional permissions such as `lambda:UpdateFunctionConfiguration` may be required.

### 6.2 Create the IAM user

1. Open **IAM → Users → Create user**.
2. Enter the user name `github-actions-lambda-deployer`.
3. Do not enable AWS Management Console access; the workflow needs programmatic access only.
4. Attach the existing policy `GitHubActionsLambdaDeployPolicy` to the user.
5. Create the user.

### 6.3 Create an access key

1. Open the newly created IAM user.
2. Select **Security credentials → Access keys → Create access key**.
3. Choose the use case for an application or workload running outside AWS (the wording may vary).
4. Acknowledge the recommendation and create the access key.
5. Securely copy the **Access key ID** and **Secret access key**.

The secret access key is shown only when it is created. Store it securely; do not paste it into source code, a workflow YAML file, or chat messages.

## 7. Configure GitHub repository secrets and variables

In your GitHub repository:

1. Open **Settings → Secrets and variables → Actions → Secrets**.
2. Create these repository secrets:

| Secret name | Value |
|---|---|
| `AWS_ACCESS_KEY_ID` | Access key ID created for the IAM user |
| `AWS_SECRET_ACCESS_KEY` | Secret access key created for the IAM user |

3. Open **Settings → Secrets and variables → Actions → Variables**.
4. Create these repository variables:

| Variable name | Value |
|---|---|
| `AWS_REGION` | Your Lambda region, for example `ap-south-1` |
| `LAMBDA_FUNCTION_NAME` | `github-actions-demo` |

Use **Secrets** for credentials and **Variables** for non-sensitive configuration. Never place access keys in repository variables or commit them to the repository.

## 8. Create the GitHub Actions workflow

Create `.github/workflows/deploy-lambda.yml`:

```yaml
name: Deploy Python application to AWS Lambda

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read

jobs:
  test-and-deploy:
    name: Test and deploy Lambda
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Run unit tests
        run: |
          python -m unittest discover -s tests -v

      - name: Package Lambda function
        run: |
          mkdir -p package
          cp app.py package/
          if [ -f requirements.txt ]; then
            python -m pip install \
              --requirement requirements.txt \
              --target package
          fi
          cd package
          zip -r ../lambda-deployment.zip .

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ vars.AWS_REGION }}

      - name: Deploy to AWS Lambda
        run: |
          aws lambda update-function-code \
            --function-name "${{ vars.LAMBDA_FUNCTION_NAME }}" \
            --zip-file fileb://lambda-deployment.zip

      - name: Wait for Lambda update to complete
        run: |
          aws lambda wait function-updated \
            --function-name "${{ vars.LAMBDA_FUNCTION_NAME }}"

      - name: Verify deployed function
        run: |
          aws lambda get-function-configuration \
            --function-name "${{ vars.LAMBDA_FUNCTION_NAME }}" \
            --query '{FunctionName:FunctionName,Runtime:Runtime,LastModified:LastModified,State:State}'
```

**Workflow explanation**

| Step | Purpose |
|---|---|
| Checkout | Downloads the repository source code to the runner. |
| Set up Python | Installs the Python runtime needed for testing and packaging. |
| Run unit tests | Stops deployment if tests fail. |
| Package | Creates a ZIP file containing the Lambda handler and dependencies. |
| Configure AWS credentials | Reads the IAM user's access key and secret key from encrypted GitHub repository secrets. |
| Deploy | Uploads the ZIP package to the existing Lambda function. |
| Wait and verify | Waits for the update and displays the function configuration. |

> **Action version note:** The workflow uses major-version tags for readability in a lab. For production, pin third-party actions to reviewed full commit SHAs and update them through a controlled process.

## 9. Push the project to GitHub

Create a repository named `aws-lambda-github-actions` in GitHub. Then run these commands from your project folder:

```bash
git init
git add .
git commit -m "Initial AWS Lambda application"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_OWNER/aws-lambda-github-actions.git
git push -u origin main
```

Replace `YOUR_GITHUB_OWNER` with your GitHub username or organization.

## 10. Verify the GitHub Actions deployment

1. Open your GitHub repository.
2. Select the **Actions** tab.
3. Open the workflow run named **Deploy Python application to AWS Lambda**.
4. Confirm that tests, packaging, AWS authentication, deployment, and verification complete successfully.
5. Open **AWS Console → Lambda → Functions → github-actions-demo**.
6. Check the **Last modified** value to confirm that the function was updated.

If the workflow fails, open the failed step and review its logs. The troubleshooting section below covers common issues.

## 11. Test the Lambda function

In the AWS Lambda console:

1. Open `github-actions-demo`.
2. Select the **Test** tab.
3. Create a test event with this JSON:

```json
{
  "name": "GitHub Actions"
}
```

4. Save and run the test.

Expected response body:

```json
{
  "message": "Hello, GitHub Actions! Deployed with GitHub Actions.",
  "status": "success"
}
```

The Lambda invocation result should show status code `200`.

You can also invoke the function using AWS CLI from an authenticated terminal:

```bash
aws lambda invoke \
  --function-name github-actions-demo \
  --payload '{"name":"CLI Test"}' \
  --cli-binary-format raw-in-base64-out \
  response.json

cat response.json
```

## 12. Perform a continuous deployment test

1. Modify the message in `app.py`, for example:

   ```python
   "message": f"Hello, {name}! Updated through CI/CD."
   ```

2. Commit and push the change:

   ```bash
   git add app.py
   git commit -m "Update Lambda response message"
   git push origin main
   ```

3. Open the **Actions** tab and monitor the new workflow run.
4. After a successful deployment, run the Lambda test again.
5. Confirm that the updated message is returned.

This demonstrates the CI/CD flow: a push to `main` triggers tests, packaging, and deployment to AWS Lambda.

## 13. Troubleshooting

| Issue | Possible reason | Resolution |
|---|---|---|
| `Unable to locate credentials` | GitHub secrets are missing or their names do not match the workflow. | Confirm `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` exist under repository Actions secrets. |
| `InvalidClientTokenId` or `SignatureDoesNotMatch` | Access key ID or secret access key is incorrect, inactive, or was copied incorrectly. | Create or rotate the IAM user's access key and update the GitHub secrets. |
| `AccessDeniedException` during deployment | IAM user lacks Lambda permissions or the policy resource ARN does not match. | Check the attached policy, AWS account ID, region, and function name. |
| `ResourceNotFoundException` | Function name or region is incorrect. | Verify `LAMBDA_FUNCTION_NAME` and `AWS_REGION` in repository variables. |
| `Runtime.ImportModuleError` | Handler file is missing or dependencies were packaged incorrectly. | Ensure `app.py` is at the ZIP root and the handler is configured as `app.lambda_handler`. |
| Tests fail | Application code or test expectations are incorrect. | Run the unit tests locally and fix failures before pushing. |
| Lambda update is still in progress | AWS is processing a previous update. | The workflow's waiter should handle normal update delays; inspect the function state if it times out. |
| `InvalidParameterValueException` for runtime | The configured Lambda runtime is unavailable or does not match the intended runtime. | Confirm the function runtime in the Lambda console and update it if required. |

## 14. Lab exercises

Complete these additional tasks:

1. Change the default name from `Developer` to your name and deploy the change.
2. Add a new `department` field to the Lambda response.
3. Add a unit test that validates the new field.
4. Modify the workflow to run tests before packaging and verify that a failing test prevents deployment.
5. Add a GitHub Actions workflow badge to the repository README.
6. Restrict the IAM deployment policy to only the Lambda function used in this lab.
7. Add a manual deployment trigger using `workflow_dispatch` and test it from the Actions tab.

## 15. Cleanup

To avoid ongoing charges and unnecessary access:

1. Delete the `github-actions-demo` Lambda function.
2. Delete `github-actions-lambda-execution-role` after the function is deleted.
3. Deactivate and delete the access key created for `github-actions-lambda-deployer`.
4. Delete the IAM user `github-actions-lambda-deployer`.
5. Delete `GitHubActionsLambdaDeployPolicy` if it is no longer used.
6. Remove the GitHub repository secrets and variables if you no longer need them.
7. Delete the GitHub repository if it was created only for this lab.

## 16. Expected learning outcomes

By completing this lab, you should be able to:

- Develop and test a basic Python AWS Lambda function.
- Explain the difference between a Lambda execution role and a CI/CD deployment role.
- Configure GitHub Actions to authenticate to AWS using IAM access keys stored as GitHub secrets.
- Understand the security considerations of long-lived access keys.
- Create a deployment package for AWS Lambda.
- Automate Lambda code deployment through a GitHub Actions workflow.
- Validate deployments and troubleshoot common IAM and deployment errors.

---

**End of lab**
