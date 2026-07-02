Execute the tutorial at: 

https://docs.aws.amazon.com/lambda/latest/dg/services-apigateway-tutorial.html

Note that you should skip the pre-requisites section - it is not necessary - so you can jump straight to the create permissions policy section.

Please be sure to run `aws configure` in your virtual machines (we already did this) before you proceed to run through the lab.  This will allow you to interact with the AWS CLI as your user.

Some considerations as other people run through the lab simultaneously:

- when creating an IAM policy, just create it with a unique name - ie add your initials to avoid conflicts

- In the “Create the function”step:
In the index.mjs on line 11 change the name of the table to something unique and be consistent

- When creating the function create it in us-west-2 , and also give the function a unique name when creating via the CLI!

- Name the APIGateway something unique as well

- sometimes the region may change on you - be sure that you are always in the `us-west-2` region
