# AWS Code Pipeline Tutorial
![Code Pushed in Master Branch](https://github.com/ankita-sharma-79119/BlogSite/assets/69841061/f6dcbd55-aa48-415c-9335-b4fcbf987f2a)

## IAM
Configure roles to be used by various AWS services for accessing each other
#### Service Role for Code Build
![codee2](https://github.com/ankita-sharma-79119/BlogSite/assets/69841061/d3539121-1e01-4142-96bd-9fcd93c00b65)

#### Service Role for Code Deploy
> * AmazonEC2FullAccess
> * AmazonS3FullAccess
> * AWSCodeDeployRole
> * AmazonEC2RoleforAWSCodeDeploy
> * AmazonEC2RoleforAWSCodeDeployLimited
> * AWSCodeDeployFullAccess

![codee3](https://github.com/ankita-sharma-79119/BlogSite/assets/69841061/b4c05ce6-6d7d-47b9-a9ce-8a9511e09e28)

#### Service Role for Code Deploy in EC2
> Permissions Granted:
> * AmazonEC2FullAccess
> * AmazonS3FullAccess
> * AWSCodeDeployFullAccess

![codee1](https://github.com/ankita-sharma-79119/BlogSite/assets/69841061/95d41d98-68e1-4e80-84a9-9622a79b8fea)

## S3 Bucket
4. Define EC2 instance
5. Define Buildspec.yml file format
6. Define CodeBuild
7. Define Appspec.yml file format
8. Define install scripts and gunicorn
9. Define CodeDeploy
