Welcome to the aws-serverless wiki!

Serverless Framework
https://www.serverless.com/

# Setup

## Install

### serverless

```shell
% npm install -g serverless

## typescript
% npx serverless create --templete aws-nodejs-typescript
```

### aws-cli
https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/getting-started-install.html

```shell
% curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
% sudo installer -pkg AWSCLIV2.pkg -target /
```

## Set Credentials

```
% serverless config credentials --provider aws --key {ACCESS KEY} --secret {SECRET KEY}
```

# Command
よく使うコマンドたち

