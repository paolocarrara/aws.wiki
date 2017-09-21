## aws
I know, it's a pretty long list of steps, but I assure you, it's gonna be good experience.

## Amazon Web Services The Right Way

## Conventions
The convention adopted to name all of your resources at aws is this:
> environment-domain-appname-[resource]

### Creating the access key to access your ec2 instances

For example:
> dev-www-shiponair

Save your access key in a safe place.

### Creating the bucket to hold all your project related files.

Go to S3 service and create a new bucket with the same name of your project.

For example:
> shiponair

In the case that the project name is already taken by another user, well, fuck it, name it whatever you want.

Now, you need to define the Resource-based permissions.

### Creating the code repository
You need to have a private or public repository at GitHub or at AWS Codecommit, doesn't matter which one, just create one and push your code to the repository.

### Configuring the Dockerfile.
The docker image will be used in the build process. So, for example, if we have an angular application we need a image with angular installed in it. Create a docker image with your project build dependencies.
If you don't know how to configure a docker image read this.

We are going to build an angular application so we need angular installed in our image builder. To make it ease, if your front end is built with angular just download our angular dockerfile and you will be fine.

After you create the dockerfile you need to create the image, to do this run:

> docker run -f (dockerfilename) -t (name:tag) .

The above command tells docker to run the docker file named 'dockerfilename' and the created image will have the 'name' name and the 'tag' tag, if you don't specify the image name it will have the same name the dockerfile used to create the image, and if you don't specify the tag name it will be named as 'latest'. Don't miss the ending dot, it tells docker the directory's build reference.

After the docker image is created we need to push it to somewhere, we are going to use the EC2 Container Registry, you could use the dockerhub and it will work too.

### Creating a docker repository
Go to the EC2 Container Service and find the Repositories section. Once there, go to 'Create repository', give your repository a name and go to 'Next step'.

Ok, now we need to push our image to the repository we just created. To do that we need the aws cli installed in our machine, if you don't have it, just read this [link]. If you already have it lets authenticate our cli with the registry we created. To do that run:

> aws ecr get-login --no-include-email --region us-east-1

Pay, attention to the region name, if you are running in another region change the command as needed.
Ok, the above command returned us a gibberish string, don't worry my dear, it is just the next command you are going to run, it is need to login our docker with the repository. Copy the command received and paste it in the command line, hit enter.

https://docs.docker.com/engine/reference/commandline/build/
Right, now we need to create the image to push to the repository. to do that run:

> docker build -t [repositoryname] .

Again, change the command as needed. In the repositoryname parameter you NEED to type your's repository name.

Now that your image was built, you need to tag it properly, fun the following:

> docker tag [repositoryname]:latest [aws-stuff]/[repositoryname]:latest

Again, change the command as needed.

Now, lets push it!

> docker push [imagename we just created]

### Adding a build specification to our project.
The Amazon CodeBuild service needs to know how to build our project, right?!
So add to the root of your project add a file called buildspec.yml. This file will contain the build specification.
If you are going to build an angular app use our buildspec.yml, download and save it to your project root directory.
Add, commit and push it to your SCV (CodeCommit or GitHub) and everything will be fine.
http://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html#build-spec-ref-syntax

### Build it!
To build the project we need the CodeBuild service. Go there.
Go in 'Create Project', give it a name, select your source provider, I will choose GitHub, select 'Use a repository in my account', select the source repository. Now, as an environment image, lets choose 'Specify a Docker image', we are going to use the image we just created. Environment type, select 'Linux'. In "Custom image type" select "Amazon ECR", in "Amazon ECR repository" choose the image you pushed. The "Amazon ECR image" choose "latest". In "Build specification" select "Use the buildspec.yml in the source code root directory". In "Artifacts: Where to put the artifacts from this build project" choose "Amazon S3". Name the artifact as will wish, I named it dev-build.zip, yeah, the .zip part is important. In bucket name choose the bucket you created earlier. In "Service role" choose "Create a service role in your account" and let CodeBuild handle it for you. In advanced settings at "Artifacts packaging" choose "Zip".
Ok, hit "Continue". Review and save.

http://docs.aws.amazon.com/AmazonECR/latest/userguide/ecr_managed_policies.html?shortFooter=true
http://docs.aws.amazon.com/IAM/latest/UserGuide/access_permissions.html#TypesPermissions
We need to add this policy to the role created by the CodeBuild: AmazonEC2ContainerRegistryReadOnly
We need to set the permissions to our ContainerRegistry for our CodeBuild to access the repository. This is done by going to our registry and setting it accessible to the CodeBuild Service role.

Now, from the "Build projects" page select your build and click on "Start build". In "Source version" you need to put the commit id, to do that, go to your SCV and find it. It is something like this "b6a9c82860067afeca4907bac9d7db59b344eddf". As soon as you find it, paste it in the "Source version" input and hit "Start build". Now, wait till the build is done.

After that you can already see your build file in the s3 bucket.

### Creting a AMI (Amazon Machine Image)
We need to deploy what we just built, so lets create an image for that. This image is will be used by the auto scaling group that we will create later.
So, to start with, lets create an instance. Choose the Ubuntu Server 16.04 AMI, select t2.micro and go in "Review and Launch", click "Launch".
In the "Key pair" pop up select the key pair we created earlier and go to "Launch stances". Wait the instance "Status Check" be "2/2 ...".

After that we are going to install all our project programs dependencies, just like we did with the docker image (unfortunately we cannot we the docker image we just created). To do that we need to log in the instance we just created. To do that do the following.

> ssh -i yourpemfile.pem ubuntu@your-instance-public-ip

If you get this error:

@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

You need to do this:

> chmod 600 yourpemfile.pem

Ok, now, update the system and install all the programs that you need for the project, things like node and npm, or composer for a php application. In this tutorial we are building an angular application, so, we are going to install what is already known in the dockerfile and we are going to install apache as well to serve our html files.

We don't need to install angular nor git.

To install apache follow those steps: https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-16-04#step-1-install-apache-and-allow-in-firewall

We need to install AWS CodeDeploy Agent, follow those instructions:
http://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent-operations-install-ubuntu.html?shortFooter=true

After you are done with the installations we can know create our AMI to deploy our app to.

To create this image go to your EC2 instances list, select the instance that you want to create the image from. Go to "Actions" from the dropdown list select "Image" then "Create image". In the image creation dialog give it a name and a description if you want to. Click on "Create image".

Now go to "AMIs" and wait till the image is created. After that go to the next step.

### Creating an Auto Scaling Group
An auto scaling group is used to keep the application running smoothly across a region. It will automatically resize the number of instances running your app based on rules you define. We are going to build a static auto scaling group, it will have only one instance and no rules to expand it. Just with the learning purpose (and because I don't know how to build those rules, sorry..).

First go to EC2 service page. Find the link to "Launch configurations". We need to create a launch configuration for our auto scaling group, so it knows how to launch or instances. Go in "Create launch configuration", go to "My AMIs", select the image we just created, select t2.micro give a name to this launcher configuration. We need to create a role to be applied to every instance created by this launch configuration, give it one that lets it see S3 buckets.
Configure the security group to accept http and https requests.
Go to "Create launch configuration".
Choose the earlier created key pair.

Now, go to "Create Auto Scaling Group", select the previously created launcher configuration and go to "Next step", give it a name. Select a subnet, any, I didn't understand their role in all of this. Click in "Configure scaling policies". Let "Keep this group at its initial size" selected and click "Review". Click "Create Auto Scaling group".
Wait for the instance in this group initialize and go to CodeDeploy section.

### CodeDeploy
Now we are going to deploy our application. In order to do that go to the CodeDeploy service and click in "Create application". In the next page, give the application a name and the deployment group too. At the "Environment configuration", in the "Auto Scaling groups" select the auto scaling group we created earlier. In the "Service Role" section you will have to create a role that lets the CodeDeploy service access your instances (AWSCodeDeployRole). Create the role and assign it to the CodeDeploy service and click "Create application".

### Adding a application specification to the project.
We need know add to our project a specification on how to the deploy our application, to do that we need to create a file called appspec.yml and add some instructions to it.


### Creating the necessary permissions and roles.

http://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file-structure.html
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-policy-structure.html#UsingWithEC2_Actions
http://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-create-iam-instance-profile.html?shortFooter=true
