# Welcome to your CDK TypeScript project

This is a blank project for CDK development with TypeScript.



The `cdk.json` file tells the CDK Toolkit how to execute your app.

## Useful commands

* `npm run build`   compile typescript to js
* `npm run watch`   watch for changes and compile
* `npm run test`    perform the jest unit tests
* `npx cdk deploy`  deploy this stack to your default AWS account/region
* `npx cdk diff`    compare deployed stack with current state
* `npx cdk synth`   emits the synthesized CloudFormation template


# links

 - s3ObjectUrl - https://deploywebappstack-deploymentfrontendbucketpeerbe50-pxzhgtc68oce.s3.us-east-1.amazonaws.com/index.html   -    //will get 403 as permission is configured only for cloudfront

 - cloudfrontUrl - https://d1ix2dyi92eqcp.cloudfront.net/


# added necessary scripts to automated builds and deploy in infra/package.json"
  - scripts added are
  - "cdk:deploy": "cdk deploy --require-approval never",
  - "deploy:frontend": "aws s3 sync ../frontend/build s3://deploywebappstack-deploymentfrontendbucketpeerbe50-pxzhgtc68oce",

  - "invalidate": "aws cloudfront create-invalidation --distribution-id E3ABCXYZ12345 --paths \"/*\"",

  - "deploy:all": "npm run build && npm run cdk:deploy && npm run deploy:frontend && npm run invalidate"


