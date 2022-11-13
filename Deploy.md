# Deploy
`% sls deploy` によるdeployの動きを観察する

## deployによって何が作られているか？
- CloudFormationにより諸々のリソースを作成していく
- ServerlessFramework 公式ドキュメントに細部記載
- [AWS CloudFormation Resource Reference](https://www.serverless.com/framework/docs/providers/aws/guide/resources) 
- リソースの命名パターンも載せてくれている
- `{Function Name}{Cloud Formation Resource Type}{Resource Name}{SequentialID, instanceId or Random String}`


## 実際に細部の動きを見てみた

```shell
##### 🍂 --verbose オプションで動作内容を表示する
 % sls deploy --verbose
Running "serverless" from node_modules

Deploying aws-serverless-ts to stage dev (ap-northeast-1)

##### 🍂 準備している
Packaging
Compiling to node14 bundle with esbuild...
Compiling with concurrency: 10
Compiling completed.
Zip function: hello - 11.98 KB [404 ms]
Retrieving CloudFormation stack
Creating CloudFormation stack
Creating new change set
Waiting for new change set to be created
Change Set did not reach desired state, retrying

##### 🍂 CloudFormationの準備を始める
Executing created change set
  CREATE_IN_PROGRESS - AWS::CloudFormation::Stack - aws-serverless-ts-dev
  CREATE_IN_PROGRESS - AWS::S3::Bucket - ServerlessDeploymentBucket
  CREATE_IN_PROGRESS - AWS::S3::Bucket - ServerlessDeploymentBucket
  CREATE_COMPLETE - AWS::S3::Bucket - ServerlessDeploymentBucket
  CREATE_IN_PROGRESS - AWS::S3::BucketPolicy - ServerlessDeploymentBucketPolicy
  CREATE_IN_PROGRESS - AWS::S3::BucketPolicy - ServerlessDeploymentBucketPolicy
  CREATE_COMPLETE - AWS::S3::BucketPolicy - ServerlessDeploymentBucketPolicy
  CREATE_COMPLETE - AWS::CloudFormation::Stack - aws-serverless-ts-dev
Uploading
Uploading CloudFormation file to S3
Uploading State file to S3
Uploading service hello.zip file to S3 (12.27 kB)
Updating CloudFormation stack
Creating new change set
Waiting for new change set to be created
Change Set did not reach desired state, retrying

##### 🍂 諸々のリソースを作り始める
Executing created change set
  UPDATE_IN_PROGRESS - AWS::CloudFormation::Stack - aws-serverless-ts-dev
  CREATE_IN_PROGRESS - AWS::Logs::LogGroup - HelloLogGroup
  CREATE_IN_PROGRESS - AWS::IAM::Role - IamRoleLambdaExecution
  CREATE_IN_PROGRESS - AWS::ApiGateway::RestApi - ApiGatewayRestApi
  CREATE_IN_PROGRESS - AWS::IAM::Role - IamRoleLambdaExecution
  CREATE_IN_PROGRESS - AWS::ApiGateway::RestApi - ApiGatewayRestApi
  CREATE_COMPLETE - AWS::ApiGateway::RestApi - ApiGatewayRestApi
  CREATE_IN_PROGRESS - AWS::Logs::LogGroup - HelloLogGroup
  CREATE_COMPLETE - AWS::Logs::LogGroup - HelloLogGroup
  CREATE_IN_PROGRESS - AWS::ApiGateway::RequestValidator - ApiGatewayAwsserverlesstsRequestValidator
  CREATE_IN_PROGRESS - AWS::ApiGateway::Resource - ApiGatewayResourceHello
  CREATE_IN_PROGRESS - AWS::ApiGateway::Resource - ApiGatewayResourceHello
  CREATE_IN_PROGRESS - AWS::ApiGateway::RequestValidator - ApiGatewayAwsserverlesstsRequestValidator
  CREATE_COMPLETE - AWS::ApiGateway::Resource - ApiGatewayResourceHello
  CREATE_IN_PROGRESS - AWS::ApiGateway::Model - ApiGatewayMethodHelloPostApplicationJsonModel
  CREATE_COMPLETE - AWS::ApiGateway::RequestValidator - ApiGatewayAwsserverlesstsRequestValidator
  CREATE_IN_PROGRESS - AWS::ApiGateway::Model - ApiGatewayMethodHelloPostApplicationJsonModel
  CREATE_COMPLETE - AWS::ApiGateway::Model - ApiGatewayMethodHelloPostApplicationJsonModel
  CREATE_COMPLETE - AWS::IAM::Role - IamRoleLambdaExecution
  CREATE_IN_PROGRESS - AWS::Lambda::Function - HelloLambdaFunction
  CREATE_IN_PROGRESS - AWS::Lambda::Function - HelloLambdaFunction
  CREATE_COMPLETE - AWS::Lambda::Function - HelloLambdaFunction
  CREATE_IN_PROGRESS - AWS::Lambda::Version - HelloLambdaVersionJrVYs3d4DhlT959giDmCBignGntQusqO9w4DsIPU
  CREATE_IN_PROGRESS - AWS::Lambda::Permission - HelloLambdaPermissionApiGateway
  CREATE_IN_PROGRESS - AWS::Lambda::Permission - HelloLambdaPermissionApiGateway
  CREATE_IN_PROGRESS - AWS::Lambda::Version - HelloLambdaVersionJrVYs3d4DhlT959giDmCBignGntQusqO9w4DsIPU
  CREATE_COMPLETE - AWS::Lambda::Version - HelloLambdaVersionJrVYs3d4DhlT959giDmCBignGntQusqO9w4DsIPU
  CREATE_COMPLETE - AWS::Lambda::Permission - HelloLambdaPermissionApiGateway
  CREATE_IN_PROGRESS - AWS::ApiGateway::Method - ApiGatewayMethodHelloPost
  CREATE_IN_PROGRESS - AWS::ApiGateway::Method - ApiGatewayMethodHelloPost
  CREATE_COMPLETE - AWS::ApiGateway::Method - ApiGatewayMethodHelloPost
  CREATE_IN_PROGRESS - AWS::ApiGateway::Deployment - ApiGatewayDeployment1668308281555
  CREATE_IN_PROGRESS - AWS::ApiGateway::Deployment - ApiGatewayDeployment1668308281555
  CREATE_COMPLETE - AWS::ApiGateway::Deployment - ApiGatewayDeployment1668308281555
  UPDATE_COMPLETE_CLEANUP_IN_PROGRESS - AWS::CloudFormation::Stack - aws-serverless-ts-dev
  UPDATE_COMPLETE - AWS::CloudFormation::Stack - aws-serverless-ts-dev
Retrieving CloudFormation stack
Removing old service artifacts from S3

##### 🍂 application-name にstage名を付与してdeploy。defaultはdev
✔ Service deployed to stack aws-serverless-ts-dev (130s)

endpoint: POST - https://XXXXXXXXXX.execute-api.ap-northeast-1.amazonaws.com/dev/hello
functions:
  hello: aws-serverless-ts-dev-hello (12 kB)

Stack Outputs:
  HelloLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:{ACCESS KEY}:function:aws-serverless-ts-dev-hello:3
  ServiceEndpoint: https://XXXXXXXXXX.execute-api.ap-northeast-1.amazonaws.com/dev
  ServerlessDeploymentBucketName: aws-serverless-ts-dev-serverlessdeploymentbucket-XXXXXXXXXX

Need a better logging experience than CloudWatch? Try our Dev Mode in console: run "serverless --console"
```