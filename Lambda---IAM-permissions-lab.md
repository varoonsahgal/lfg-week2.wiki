# Lab: Create a DynamoDB Table from AWS Lambda

## Lab Overview

In this lab, you will create an AWS Lambda function that creates a DynamoDB table.

The main lesson is:

> A Lambda function can only do what its IAM execution role allows it to do.

You will first create a Lambda function with basic Lambda permissions. Then you will run code that tries to create a DynamoDB table. The function will fail with a permissions error.

That failure is intentional.

After that, you will update the Lambda execution role, give it DynamoDB permissions, run the function again, and confirm that the DynamoDB table was created successfully.

By the end of this lab, you should understand:

- What a Lambda execution role is
- Why Lambda needs IAM permissions to call other AWS services
- Why valid code can still fail because of missing permissions
- How Lambda can use the AWS SDK for Python, `boto3`, to call DynamoDB
- Why IAM permissions are central to AWS security

---

## Big Idea

In AWS, code does not automatically get permission to do things.

Even if your Python code says:

```python
dynamodb.create_table(...)
```

AWS still checks whether the Lambda function is allowed to perform that action.

The question AWS asks is:

```text
Is this Lambda function allowed to call dynamodb:CreateTable?
```

That question is answered by IAM.

---

## Architecture for This Lab

```text
You click Test
      |
      v
AWS Lambda function runs
      |
      v
Lambda assumes its execution role
      |
      v
IAM checks the role's permissions
      |
      v
If allowed, Lambda creates a DynamoDB table
```

---

# Part 1: Navigate to the AWS Console

1. Navigate to the AWS Console.

2. Make sure that you are in the following AWS region:

```text
us-west-2
```

AWS resources are regional. A Lambda function created in `us-west-2` is separate from a Lambda function created in `us-east-1`.

If you create your Lambda function in one region and then look for it in another region, it may look like the function disappeared. It did not disappear. You are just looking in the wrong region.

---

# Part 2: Create the Lambda Function

1. In the AWS Console search bar, search for:

```text
Lambda
```

2. Open the AWS Lambda service.

3. Click **Create function**.

4. Make sure **Author from scratch** is selected.

5. In the **Basic information** section, configure the function:

| Setting | Value |
|---|---|
| Function name | `<YourFullNameHere>CreateDynamoDBTable` |
| Runtime | Latest available Python 3.x runtime |
| Architecture | x86_64 |
| Permissions | Create a new role with basic Lambda permissions |

Example function name:

```text
VaroonSahgalCreateDynamoDBTable
```

6. Under **Permissions**, choose the option to create a new role with basic Lambda permissions.

7. Click **Create function**.

---

## What Did We Just Create?

You created a Lambda function.

A Lambda function is serverless compute. That means you provide the code, and AWS runs it for you without requiring you to manage an EC2 server.

But another important thing was created in the background:

```text
An IAM execution role
```

The execution role is the identity the Lambda function uses when it runs.

---

## Basic Lambda Permissions Are Not Full AWS Permissions

The “basic Lambda permissions” role usually allows the Lambda function to write logs to Amazon CloudWatch Logs.

That is useful because it lets you see errors and output from your function.

However, basic Lambda permissions do not automatically allow your function to create DynamoDB tables, upload files to S3, start EC2 instances, or access every AWS service.

Basic Lambda permissions are not “do anything in AWS” permissions.

---

# Part 3: Add the Lambda Function Code

After the Lambda function is created, scroll down to the code editor.

Replace the starter code with the following code.

Before deploying, update this line:

```python
TABLE_NAME = "ReplaceWithYourNameHere-Table"
```

Use your own name or initials.

Example:

```python
TABLE_NAME = "VaroonSahgal-Table"
```

## Lambda Code

```python
import json

# AWS SDK for Python
import boto3

# Import ClientError so we can handle AWS service errors cleanly
from botocore.exceptions import ClientError

# Create a DynamoDB client.
# This client will use the permissions from the Lambda execution role.
dynamodb = boto3.client("dynamodb")

# Change this table name to something unique for you.
TABLE_NAME = "ReplaceWithYourNameHere-Table"


def lambda_handler(event, context):
    try:
        # Create a DynamoDB table
        table = dynamodb.create_table(
            TableName=TABLE_NAME,
            KeySchema=[
                {
                    "AttributeName": "id",
                    "KeyType": "HASH"  # Partition key
                },
                {
                    "AttributeName": "name",
                    "KeyType": "RANGE"  # Sort key
                }
            ],
            AttributeDefinitions=[
                {
                    "AttributeName": "id",
                    "AttributeType": "N"
                },
                {
                    "AttributeName": "name",
                    "AttributeType": "S"
                }
            ],

            # On-demand billing is simple for a lab.
            # We do not need to configure read/write capacity units.
            BillingMode="PAY_PER_REQUEST"
        )

        return {
            "statusCode": 200,
            "body": json.dumps({
                "message": "Success! DynamoDB table creation started.",
                "tableName": TABLE_NAME,
                "tableStatus": table["TableDescription"]["TableStatus"]
            })
        }

    except ClientError as error:
        error_code = error.response["Error"]["Code"]
        error_message = error.response["Error"]["Message"]

        # If the table already exists, return a friendly message.
        # This makes the function safer to run more than once.
        if error_code == "ResourceInUseException":
            return {
                "statusCode": 200,
                "body": json.dumps({
                    "message": "The table already exists.",
                    "tableName": TABLE_NAME
                })
            }

        # For all other AWS errors, return the error details.
        return {
            "statusCode": 500,
            "body": json.dumps({
                "message": "The function failed.",
                "errorCode": error_code,
                "errorMessage": error_message
            })
        }
```

---

## What Is `boto3`?

`boto3` is the AWS SDK for Python.

An SDK is a library that lets your code call AWS services.

This line creates a DynamoDB client:

```python
dynamodb = boto3.client("dynamodb")
```

That client lets your Python code call DynamoDB APIs such as:

```python
create_table()
```

But remember:

> `boto3` gives your code the ability to ask AWS to do something. IAM decides whether AWS says yes.

---

## What Is the Partition Key?

This table uses two keys:

```text
id      -> partition key
name    -> sort key
```

The partition key decides how DynamoDB distributes and looks up data.

The sort key lets you store multiple related items under the same partition key and sort or query them more flexibly.

For this lab, the exact table design is not the main point.

The main point is that Lambda is attempting to call the DynamoDB `CreateTable` API.

---

## Why Use `PAY_PER_REQUEST`?

The original version of this lab used provisioned throughput:

```python
ProvisionedThroughput={
    "ReadCapacityUnits": 10,
    "WriteCapacityUnits": 10
}
```

That works, but it introduces another concept: capacity planning.

For this lab, the focus is Lambda and IAM permissions.

So this version uses:

```python
BillingMode="PAY_PER_REQUEST"
```

This is also called on-demand capacity mode.

It keeps the lab simpler.

---

# Part 4: Deploy the Lambda Function

1. Click **Deploy**.

Important:

> Deploying a Lambda function does not run it.

Deploying only saves the latest code to AWS Lambda.

To actually run the code, you must invoke the function.

In this lab, you will invoke the function using a test event.

---

## Deploy vs. Test

This is a common beginner confusion.

```text
Deploy = Save the code to Lambda
Test   = Run the Lambda function
```

If you change the code but forget to click **Deploy**, Lambda may still run the older version of your code.

---

# Part 5: Create a Test Event

1. Click **Test**.

2. Create a new test event.

3. Name the test event:

```text
EmptyTestEvent
```

4. Use an empty JSON object:

```json
{}
```

5. Click **Save** or **Create**, depending on what the console shows.

6. Click **Test**.

---

## Why Is the Test Event Empty?

Lambda functions receive an `event` object.

For example:

- An API Gateway request sends HTTP request data.
- An S3 trigger sends bucket and object information.
- A DynamoDB stream sends table change data.

In this lab, the function does not need input.

It simply tries to create a DynamoDB table.

So an empty event is fine:

```json
{}
```

---

# Part 6: Observe the Permission Error

After clicking **Test**, the function should fail.

You should see an error similar to:

```text
AccessDeniedException
```

or:

```text
not authorized to perform: dynamodb:CreateTable
```

This is expected.

Do not panic.

This is the most important learning moment in the lab.

---

## The Code Is Not the Problem

At this point, it is tempting to think:

> “My Python code must be wrong.”

But in this case, the code is doing exactly what we asked it to do.

The problem is that the Lambda function’s execution role does not have permission to create a DynamoDB table.

The function is basically saying:

```text
AWS, please create a DynamoDB table.
```

AWS is replying:

```text
I know who you are, but you are not allowed to do that.
```

That is IAM authorization in action.

---

## Authentication vs. Authorization

Two different questions are being answered here.

### Authentication

```text
Who are you?
```

AWS knows the request is coming from the Lambda execution role.

### Authorization

```text
What are you allowed to do?
```

The execution role does not yet have permission to call `dynamodb:CreateTable`.

So AWS denies the request.

---

# Part 7: Open the Lambda Execution Role

Now you will update the permissions for the Lambda execution role.

1. Open your `CreateDynamoDBTable` Lambda function.

2. Click the **Configuration** tab.

3. Click the **Permissions** tab.

4. Under **Execution role**, click the role name.

Image URL:
https://user-images.githubusercontent.com/25653204/232485922-d1f38525-a527-44d1-839b-aa0273bfdc2c.png

---

## What Is the Execution Role?

The execution role is the IAM role that Lambda assumes when it runs your function.

You can think of it like this:

```text
The Lambda function does not use your personal AWS permissions when it runs.
It uses the execution role's permissions.
```

That is why your own AWS user might be able to create a DynamoDB table, but the Lambda function cannot.

They are different identities.

---

# Part 8: Attach DynamoDB Permissions

In the IAM role page, click:

```text
Add permissions → Attach policies
```

Image URL:
https://user-images.githubusercontent.com/25653204/232485950-e99f9eeb-c890-4bd7-a962-2c3fc8774cbc.png

Search for:

```text
dynamodb
```

Select:

```text
AmazonDynamoDBFullAccess
```

Then click:

```text
Add permissions
```

Image URL:
https://user-images.githubusercontent.com/25653204/232486001-74394989-3b92-4b3fc8774cbc.png
```

Correction: Use this image URL for the policy selection screenshot:

```text
https://user-images.githubusercontent.com/25653204/232486001-74394989-3b92-4b3e-b655-d4515a69b2a9.png
```

---

## Important Security Note

For a beginner lab, attaching `AmazonDynamoDBFullAccess` is a simple way to demonstrate the concept.

It proves that the previous failure was caused by missing permissions.

However, in a real production environment, this policy is broader than necessary.

A more secure production-style policy would grant only the specific permissions the function needs, such as:

```text
dynamodb:CreateTable
dynamodb:DescribeTable
```

And ideally, only for the specific table resource.

The simple beginner fix is:

```text
Give the function DynamoDB full access so the lab works.
```

The professional security principle is:

```text
Give the function only the permissions it needs.
```

---

# Optional Advanced Version: Least-Privilege Policy

Instead of attaching `AmazonDynamoDBFullAccess`, you can create an inline policy with narrower permissions.

This is a better real-world pattern.

Use this version if you are ready for more IAM detail.

Replace:

```text
<ACCOUNT_ID>
```

with your AWS account ID.

Replace:

```text
<YourTableName>
```

with your actual DynamoDB table name.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCreateSpecificDynamoDBTable",
      "Effect": "Allow",
      "Action": [
        "dynamodb:CreateTable",
        "dynamodb:DescribeTable"
      ],
      "Resource": "arn:aws:dynamodb:us-west-2:<ACCOUNT_ID>:table/<YourTableName>"
    }
  ]
}
```

## Least Privilege

Least privilege means:

```text
Give the function only the permissions it needs, and nothing more.
```

This is one of the most important security ideas in AWS.

The beginner move is:

```text
Give it full access so it works.
```

The professional move is:

```text
Give it exactly enough access to do the job.
```

---

# Part 9: Test the Lambda Function Again

1. Navigate back to your AWS Lambda function.

2. Click **Test** again.

This time, the function should succeed.

You should see a success message similar to this:

Image URL:
https://user-images.githubusercontent.com/25653204/232487480-97c1f06b-3cb0-4b23-8abc-91ee838597cf.png

Your output may look something like this:

```json
{
  "statusCode": 200,
  "body": "{\"message\": \"Success! DynamoDB table creation started.\", \"tableName\": \"YourName-Table\", \"tableStatus\": \"CREATING\"}"
}
```

---

## Why Did It Work This Time?

The code did not fundamentally change.

The test event did not fundamentally change.

The major thing that changed was IAM permissions.

Before:

```text
Lambda execution role did not have DynamoDB permissions.
```

After:

```text
Lambda execution role has DynamoDB permissions.
```

That is why the same type of request now succeeds.

---

## AWS Services Still Need Permission to Talk to Each Other

Lambda does not have special automatic access to DynamoDB just because both services are in AWS.

AWS services still use IAM permissions when they interact.

The pattern looks like this:

```text
Lambda function
   |
   | uses execution role
   v
IAM checks permissions
   |
   | if allowed
   v
DynamoDB API call succeeds
```

This same idea applies to many AWS service combinations:

```text
Lambda → S3
Lambda → DynamoDB
Lambda → SQS
Lambda → SNS
EC2 → S3
ECS task → Secrets Manager
```

The service needs an IAM identity with the right permissions.

---

# Part 10: Verify the Table in DynamoDB

1. In the AWS Console search bar, search for:

```text
DynamoDB
```

2. Open the **DynamoDB** service.

3. In the left navigation menu, click:

```text
Tables
```

4. Look for the table you created.

It should have the name you used in your Lambda code.

Example:

```text
VaroonSahgal-Table
```

You should be able to see the table under **Tables**:

Image URL:
https://user-images.githubusercontent.com/25653204/232794109-d765c6c2-d406-41c3-b4df-7c437e4a7814.png

---

## What Actually Got Created?

Your Lambda function created a DynamoDB table with:

| Component | Value |
|---|---|
| Table name | Your custom table name |
| Partition key | `id` |
| Partition key type | Number |
| Sort key | `name` |
| Sort key type | String |
| Billing mode | On-demand |

---

# Part 11: Run the Lambda Function One More Time

Return to your Lambda function and click **Test** one more time.

This time, the table already exists.

Because the updated function handles that scenario, you should see a friendly message instead of an ugly crash.

Example:

```json
{
  "statusCode": 200,
  "body": "{\"message\": \"The table already exists.\", \"tableName\": \"YourName-Table\"}"
}
```

---

## Why Handle “Table Already Exists”?

Cloud operations are often retried.

A person may click a button twice.

A script may rerun.

A deployment pipeline may re-execute a step.

A network issue may cause a retry.

Good cloud code should handle repeated execution gracefully when possible.

This idea is called:

```text
Idempotency
```

An idempotent operation can be safely repeated without causing unexpected duplicate work or confusing failures.

---

# Part 12: Clean Up Your Resources

Do not skip cleanup.

Even though this lab uses small resources, cleaning up is a good AWS habit.

---

## Delete the DynamoDB Table

1. Open **DynamoDB**.

2. Click **Tables**.

3. Select the table you created.

4. Click **Delete**.

5. Confirm the deletion.

---

## Delete the Lambda Function

1. Open **Lambda**.

2. Select your Lambda function.

3. Click **Actions**.

4. Click **Delete**.

5. Confirm the deletion.

---

## Delete the IAM Role

1. Open **IAM**.

2. Click **Roles**.

3. Search for the role created for your Lambda function.

4. Delete the role if it was created only for this lab.

---

# Lab Summary

In this lab, you created a Lambda function that uses Python and `boto3` to call DynamoDB.

The first test failed because the Lambda function did not have permission to create a DynamoDB table.

Then you updated the Lambda execution role with DynamoDB permissions.

After that, the same Lambda function successfully created the table.

The key lesson is:

> Lambda runs the code, but IAM controls what the code is allowed to do.

---

# Key Takeaways

- Lambda is serverless compute.
- DynamoDB is a serverless NoSQL database.
- `boto3` is the AWS SDK for Python.
- Lambda functions run using an IAM execution role.
- Basic Lambda permissions usually allow logging, not full AWS access.
- A Lambda function needs explicit permission to call DynamoDB.
- An `AccessDeniedException` often means the code ran, but IAM blocked the AWS API call.
- Adding permissions to the execution role changes what the function can do.
- Broad policies are useful for simple demos, but least privilege is better for production.
- Deploying a Lambda function saves the code; testing invokes the code.
- AWS services do not automatically trust each other.
- IAM is the security layer that controls service-to-service access.

---

# Review Questions

## 1. Why did the Lambda function fail the first time?

Because the Lambda execution role did not have permission to call `dynamodb:CreateTable`.

The function existed. The code ran. But IAM denied the DynamoDB API call.

---

## 2. Did the function use your personal AWS user permissions?

No.

When Lambda runs, it uses its execution role.

Your AWS console user and the Lambda function are different identities.

---

## 3. Why is the execution role so important?

The execution role determines what the Lambda function can do in AWS.

If the role allows DynamoDB access, the function can call DynamoDB.

If the role does not allow DynamoDB access, the function is blocked.

---

## 4. Why did attaching DynamoDB permissions fix the issue?

Because IAM now allowed the Lambda execution role to call DynamoDB APIs.

The code was asking DynamoDB to create a table. After the permissions were added, AWS authorized that request.

---

## 5. Why might `AmazonDynamoDBFullAccess` be risky in production?

Because it grants broad DynamoDB permissions.

In production, you usually want a smaller policy that allows only the exact actions and resources needed.

---

## 6. What is the difference between deploying and testing a Lambda function?

Deploying saves the function code.

Testing runs the function.

```text
Deploy = upload/save code
Test   = invoke/run code
```

---

## 7. Why did we use an empty test event?

Because this function does not require input.

The purpose of the function is simply to create a DynamoDB table with a hardcoded table name.

---

## 8. What does `boto3.client("dynamodb")` do?

It creates a Python client object that can call DynamoDB APIs.

But the client is still governed by IAM permissions.

---

## 9. Why is the “not authorized” error useful in this lab?

Because it proves that AWS is enforcing permissions.

The error shows that AWS does not allow code to perform actions unless the identity has permission.

---

## 10. What would happen if this Lambda function had permission to delete tables too?

Then the function could potentially delete DynamoDB tables if the code called the delete-table API.

That is why permissions should be carefully scoped.