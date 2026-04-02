# Python Hello World Lambda

This project contains a minimal Python AWS Lambda function and a `buildspec.yml`
for deploying it from AWS CodeBuild.

## Files

- `app.py`: Lambda handler entrypoint.
- `requirements.txt`: Python dependencies installed during the build.
- `buildspec.yml`: CodeBuild steps to package and deploy the Lambda.

## Lambda configuration

Create an AWS Lambda function with:

- Runtime: Python 3.11
- Handler: `app.lambda_handler`

## CodeBuild configuration

Use this repository as the CodeBuild source and make sure the build environment
can run the AWS CLI.

Set this environment variable in the CodeBuild project:

- `LAMBDA_FUNCTION_NAME`: the name of the Lambda function to update

You can keep the intended value documented locally in an env template:

```dotenv
LAMBDA_FUNCTION_NAME=my-hello-lambda
```

For AWS CodeBuild, add the same key/value in the project configuration under
Environment variables.

The CodeBuild service role also needs permission to update the Lambda function,
for example:

- `lambda:UpdateFunctionCode`

## Deployment flow

When CodeBuild runs:

1. It installs dependencies into a packaging directory.
2. It copies `app.py` into that directory.
3. It creates `lambda.zip`.
4. It runs `aws lambda update-function-code` against the configured function.
