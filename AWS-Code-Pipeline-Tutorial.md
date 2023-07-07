![Code Pushed in Master Branch](https://github.com/ankita-sharma-79119/BlogSite/assets/69841061/f6dcbd55-aa48-415c-9335-b4fcbf987f2a)

# IAM
Configure roles to be used by various AWS services for accessing each other
### Service Role for Code Build
![codee2](https://github.com/ankita-sharma-79119/BlogSite/assets/69841061/d3539121-1e01-4142-96bd-9fcd93c00b65)

### Service Role for Code Deploy
> * AmazonEC2FullAccess
> * AmazonS3FullAccess
> * AWSCodeDeployRole
> * AmazonEC2RoleforAWSCodeDeploy
> * AmazonEC2RoleforAWSCodeDeployLimited
> * AWSCodeDeployFullAccess

![codee3](https://github.com/ankita-sharma-79119/BlogSite/assets/69841061/b4c05ce6-6d7d-47b9-a9ce-8a9511e09e28)

### Service Role for Code Deploy in EC2
> Permissions Granted:
> * AmazonEC2FullAccess
> * AmazonS3FullAccess
> * AWSCodeDeployFullAccess

![codee1](https://github.com/ankita-sharma-79119/BlogSite/assets/69841061/95d41d98-68e1-4e80-84a9-9622a79b8fea)

# S3 Bucket
This will be used to store the repository data from github after the build process and this only will be further used by Code Deploy to upload and run the application on EC2 instance.

# EC2 instance
This instance will be the main storage unit used to deploy the application. Once the instance is launched, we will modify its IAM role to assign it the Service role created before in IAM for EC2 Code Deploy.

![image](https://github.com/ankita-sharma-79119/BlogSite/assets/69841061/da42cd79-cdd5-4f9d-aad0-e39bb10c157d)

![image](https://github.com/ankita-sharma-79119/BlogSite/assets/69841061/857f847e-b39a-430e-b6ee-7cbdf19a8efe)

# CodeBuild
In this step, we will create the project artifacts. For this, we will need to provide the information on how the CodeBuild should use the data available in repository and create a build artifact in the S3 bucket. This is done in the buildspec.yml file, which is a yaml file in which we can define various supporting variables and the necessary commands that are to be executed in different stages of the build.

Below is the link that can be used to understand the available syntaxes and learn more about the yml file:
https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html#build-spec-ref-name-storage

> buildspec.yml used in this project link: https://github.com/ankita-sharma-79119/BlogSite/tree/main

Once the yml file is created, we will create a new CodeBuild instance and set the below mentioned properties

### Source Repository
![image](https://github.com/ankita-sharma-79119/BlogSite/assets/69841061/8f3fa9c5-6721-4d72-b787-838fa9719b62)

### Hook to trigger the build
![image](https://github.com/ankita-sharma-79119/BlogSite/assets/69841061/26b7ac4f-eda7-49b0-a9ab-2b497e2ca636)

### Assign the Service role created in IAM for CodeBuild
![image](https://github.com/ankita-sharma-79119/BlogSite/assets/69841061/6986faba-8975-4194-88a3-732a82910ea6)

### Update BuildSpec path
![image](https://github.com/ankita-sharma-79119/BlogSite/assets/69841061/120f7b6f-0b80-47a7-8eaa-59e694a507c3)

### Config S3 bucket
![image](https://github.com/ankita-sharma-79119/BlogSite/assets/69841061/3e28460d-3ad3-44cf-b148-9bb170174b79)

# CodeDeploy
In this step, we will upload the project artifacts in EC2 instance and deploy them. For this, we will need appspec.yml to provide the information on how the code is to be extracted and finally deployed on the system. It is a yaml file in which we define variables required and the necessary commands that are to be executed in different stages of the build.

Below is the link for more info on appspec.yml:
https://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file.html

> appspec.yml used in this project link: https://github.com/ankita-sharma-79119/BlogSite/tree/main

> Install scripts can be referenced on link: https://github.com/ankita-sharma-79119/BlogSite/tree/main/scripts