# AWS Lambda with Terraform

## Minimum required parameters

```hcl
resource "aws\_lambda\_function" "example" {
  function\_name = "my-lambda-function"          # Required
  role          = aws\_iam\_role.lambda\_role.arn  # Required (IAM role ARN)
  handler       = "index.handler"               # Required (e.g. file.function)
  runtime       = "nodejs20.x"                  # Required (python3.12, nodejs20.x, java21, etc.)

  # One of these two is required:
  filename      = "lambda.zip"                  # Path to your zip file
  # OR
  # s3\_bucket     = "my-bucket"
  # s3\_key        = "lambda.zip"
}
```

## Create the Lambda zip file

First create a simple `index.js` file:

```js
exports.handler = async (event) => {
  return {
    statusCode: 200,
    body: JSON.stringify({ message: "Hello from Lambda!" }),
  };
};
```

Then zip it based on your OS:

### Linux / macOS

```bash
zip lambda.zip index.js
```

### Windows (PowerShell)

```powershell
Compress-Archive -Path index.js -DestinationPath lambda.zip
```

### Windows (Git Bash)

```bash
powershell.exe -Command "Compress-Archive -Path index.js -DestinationPath lambda.zip"
```

## Common useful parameters (recommended)

|Parameter|Example|Purpose|
|-|-|-|
|`timeout`|`30`|Timeout in seconds (default 3)|
|`memory\_size`|`128` / `256` / `512`|Memory in MB (default 128)|
|`environment`|`{ variables = { ENV = "prod" } }`|Environment variables|
|`description`|`"My function description"`|Optional description|
|`tags`|`{ Name = "my-lambda" }`|Tags|
|`source\_code\_hash`|`filebase64sha256("lambda.zip")`|Forces update when code changes|
|`layers`|`\["arn:aws:lambda:..."]`|Lambda layers|
|`vpc\_config`|subnet + security group|If it needs to run inside VPC|
|`architectures`|`\["arm64"]` or `\["x86\_64"]`|Architecture|

## Complete basic example

```hcl
resource "aws\_lambda\_function" "example" {
  function\_name    = "my-lambda-function"
  role             = aws\_iam\_role.lambda\_exec.arn
  handler          = "index.handler"
  runtime          = "nodejs20.x"
  filename         = "lambda.zip"
  source\_code\_hash = filebase64sha256("lambda.zip")

  timeout     = 30
  memory\_size = 256

  environment {
    variables = {
      ENV = "dev"
    }
  }

  tags = {
    Name = "my-lambda"
  }
}
```

## What you also need (usually)

* **IAM Role** for Lambda (with `lambda.amazonaws.com` trust policy + basic execution permissions)
* **Lambda code** packaged as a `.zip` file
* (Optional) CloudWatch Logs permissions

