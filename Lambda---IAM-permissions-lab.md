1. Navigate to the AWS Console.  Please ensure that you are in the `us-west-2` region.
2. Navigate to AWS Lambda via the search bar.
3. Click Create function.
4. Ensure that Author from scratch is selected.
5. In the Basic information section, set the following values:
    * Function name: “<YourFullNameHere>CreateDynamoDBTable"
    * Runtime: Python 3.7
6. In Permissions, create a new role with basic Lambda permissions.
7. Create the Lambda function.
8. Copy and paste the Lambda function code here - but modify the table name to something like `YourFullName-Table` :

```python
import json

#AWS SDK for Python
import boto3 

#client for DynamoDB
dynamodb = boto3.client('dynamodb')

def lambda_handler(event, context):
    
    #create table
    table = dynamodb.create_table(
        TableName='ReplaceWithYourNameHere-Table',
        KeySchema=[
            {
                'AttributeName': 'id',
                'KeyType': 'HASH'  # Partition key
            },
            {
                'AttributeName': 'name',
                'KeyType': 'RANGE'  # Sort key
            }
        ],
        AttributeDefinitions=[
            {
                'AttributeName': 'id',
                'AttributeType': 'N'
            },
            {
                'AttributeName': 'name',
                'AttributeType': 'S'
            },

        ],
        ProvisionedThroughput={
            'ReadCapacityUnits': 10,
            'WriteCapacityUnits': 10
        }
    )
    
    return {
        'statusCode': 200,
        'body': json.dumps('Success')
    }
```



9. Deploy the Lambda function.  Note that deploy here does not actually execute the Lambda, but rather uploads/deploys it to the AWS servers.  When you create or update a Lambda function in AWS, the function is not automatically executed. Instead, you must explicitly trigger the function by invoking it with specific inputs - in the next step we will do just that with a test event!

1. Click Test.
2. Create an empty test event.  In other words, leave the JSON test event just an empty set of curly braces - “{ }”
3. Name the test event.
4. Click Create.
5. Click Deploy.
6. Click Test.
7. Observe the "not authorized" error message.



1. Open the CreateDynamoDBTable Lambda function.
2. Click the Configuration tab.
3. Click the Permissions tab.
4. Click the execution role name.

<img width="1321" alt="Screen Shot 2023-04-17 at 8 20 30 AM" src="https://user-images.githubusercontent.com/25653204/232485922-d1f38525-a527-44d1-839b-aa0273bfdc2c.png">


21. Then, click on Add Permissions->Attach Policies:

<img width="1072" alt="VaroonCreateDynamoDBTable-role-06knoegy" src="https://user-images.githubusercontent.com/25653204/232485950-e99f9eeb-c890-4bd7-a962-2c3fc8774cbc.png">


22. Search for dynamodb, and then select the AmazonDBFullAccess Policy -> then click on “Add Permissions”:

<img width="1330" alt="Screen Shot 2023-04-17 at 8 28 29 AM" src="https://user-images.githubusercontent.com/25653204/232486001-74394989-3b92-4b3e-b655-d4515a69b2a9.png">

￼
23. Navigate back to your AWS Lambda and test the function again.

24. Observe that the table was created successfully in DynamoDB this time around.  This is because the lambda now has the right permissions

You should see this success message:

<img width="1261" alt="Screen Shot 2023-04-17 at 8 43 37 AM" src="https://user-images.githubusercontent.com/25653204/232487480-97c1f06b-3cb0-4b23-8abc-91ee838597cf.png">

Congrats!  Now you have seen how to assign IAM permissions to a lambda function!

25.  You should also be able to navigate to the dynamoDB AWS service by searching for it up top in the AWS console.  Then, you should be able to see the table you just created by going to "Tables" on the left hand side:

<img width="1593" alt="Screen Shot 2023-04-18 at 9 35 18 AM" src="https://user-images.githubusercontent.com/25653204/232794109-d765c6c2-d406-41c3-b4df-7c437e4a7814.png">
