You can change some things in order to create automatic deployments for your app.  

I used GitHub Actions to set up a workflow for you. Here's what happens in the workflow: create a JAR file, containerize using Docker, push the Docker image to ECR, and trigger a redeployment. From there the ECS service will run it.

Let's break down what's going on...

1. We will add the ability to create a JAR file (Java ARchive file). Inside `pom.xml`, please add between your `<build>` tags the maven plugin (for creating the JAR file, which is necessary to deploy your app)  as well as `<finalName>NFL_Discord_Server_Bot</finalName>` (this makes sure that the output JAR file name (with dependencies) will be `NFL_Discord_Server_Bot-jar-with-dependencies.jar`, but if you wanna change that you can simply change that name here. btw, the `-with-dependencies` part is important because that tells it to utilize the dependencies you've specified).
For reference, I have this added in `pom.xml` (lines 52-76):
```xml
  <finalName>NFL_Discord_Server_Bot</finalName>
  <plugins>
      <plugin>
          <artifactId>maven-assembly-plugin</artifactId>
          <version>3.3.0</version>
          <configuration>
              <archive>
                  <manifest>
                      <mainClass>org.example.MyBot</mainClass>
                  </manifest>
              </archive>
              <descriptorRefs>
                  <descriptorRef>jar-with-dependencies</descriptorRef>
              </descriptorRefs>
          </configuration>
          <executions>
              <execution>
                  <phase>package</phase>
                  <goals>
                      <goal>single</goal>
                  </goals>
              </execution>
          </executions>
      </plugin>
  </plugins>
```
2. Great, so now we've told the app what it'll use to make the JAR file, but we haven't actually generated it yet. You could do this locally to test it out by running `mvn clean package` to build the JAR file, then run it using `mvn exec:java -Dexec.mainClass="org.example.MyBot"`. Make sure your BOT_TOKEN is set as an environment variable when you run this locally (if you haven't configured your code to retrieve it from a .env file in local dev).

Your bot should be now running!

3. The next step involves containerization as a step in deployment. Docker is a platform providing containerized services, using OS-level virtualization to deploy software in compact, portable units known as containers. we're going to use Docker to containerize this application. you can view how I did this in the Dockerfile:
```docker
# Specify Java version
FROM openjdk:17

# Set the working directory inside the container
WORKDIR /app

# Pass env variable(s)
ARG BOT_TOKEN
ENV BOT_TOKEN=${BOT_TOKEN}

# Copy the JAR file from the local file system to the container
COPY target/NFL_Discord_Server_Bot-jar-with-dependencies.jar /app/NFL_Discord_Server_Bot-jar-with-dependencies.jar

# Run the JAR file
CMD ["java", "-jar", "NFL_Discord_Server_Bot-jar-with-dependencies.jar"]
```
You can see here that it will take the JAR file and copy it into our container, which is essentially a snapshot of our program/environment. Notice also that the environment variable BOT_TOKEN is passed into the Docker container, too; you can think of it a little bit like SSH-ing into a VM and setting the environment variable inside it (but note they aren't the exact same; Docker shares the host system's kernel, whereas VMs operate as entirely separate entities).

You can run this locally to test it, too:
* Make sure you are in the correct directory (the one the Dockerfile is in): `cd NFL_Discord_Server_Bot`
* To build the image, run `docker build -t nfl-discord-bot .` In this case, "nfl-discord-bot" is the image name but you could make this whatever you wanted.
* To run the image, run `docker run nfl-discord-bot`

Your bot should now be running!

4. But how do we do this automatically in a CI/CD pipeline? I'm so glad you asked. Here's where GitHub Actions comes in handy. I chose this because it's a convenient way to create automated workflows within GitHub itself (which you're already using) without having to use any external stuff. It's written in YAML, a declarative, human-readable data serialization language. 

In the following (`cicd.yml`), we are telling our repository that whenever someone makes a change to the main branch, we will trigger this automatic workflow. In the workflow, we define a job for it to do, in this case building and pushing. First, it checks out the code (meaning it retrieves the current code from the repository). Then, it sets up Java; in this case, I specified the version as 17 since that's what you guys were using, and the distribution as corretto, since that is Amazon's distribution and we are going to be using AWS services later. Next, we build the JAR file (remember when we did this manually earlier? Now we are just telling the workflow to do the same thing for us). Then, we have to login to AWS. Let's put a pin in this for now, all you need to know is you'll need an account configured, but I'm just using mine for now. We need this in order to upload our Docker image to a registry, so that we can later pull it from said registry in order to run it remotely. The last step in this file is to build and push the container to the registry (we also tag it as LATEST so that the service running the container knows which is the most recent image). And the new deployment will be triggered thanks to configurations on the AWS end. 

```yaml
name: Build and Push to ECR

on:
  push:
    branches: # Add the branch(es) you want to trigger the workflow
      - main

  workflow_dispatch:  # Allows manual execution

jobs:
  build-and-push:
    runs-on: ubuntu-latest

    env:
      BOT_TOKEN: ${{ secrets.BOT_TOKEN }} # Retrieve the bot token from an environment variable set in this repo's secrets manager

    steps:
      - name: Checkout code
        uses: actions/checkout@v3  # This action checks out your repository's code

      - name: Set up Java
        uses: actions/setup-java@v3  # Sets up the Java environment
        with:
          distribution: 'corretto'
          java-version: '17'  # Specify the Java version you need

      - name: Build with Maven
        run: mvn clean package  # Builds the Java project JAR file
        working-directory: NFL_Discord_Server_Bot  # Specifies the working directory

      - name: Login to Amazon ECR
        run: aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin ${{ secrets.AWS_ACCOUNT_NUMBER }}.dkr.ecr.us-east-1.amazonaws.com
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          AWS_DEFAULT_REGION: us-east-1

      - name: Build and push Docker image to Amazon ECR, and trigger new ECS service deployment
        run: |
          docker build -t nfl-discord-bot --build-arg BOT_TOKEN=${BOT_TOKEN} .
          docker tag nfl-discord-bot:latest ${{ secrets.AWS_ACCOUNT_NUMBER }}.dkr.ecr.us-east-1.amazonaws.com/nfl-discord-bot:latest
          docker push ${{ secrets.AWS_ACCOUNT_NUMBER }}.dkr.ecr.us-east-1.amazonaws.com/nfl-discord-bot:latest
          aws ecs update-service --cluster discord-bot --service test-nfl-discord-bot --force-new-deployment > /dev/null 2>&1
        working-directory: NFL_Discord_Server_Bot  # Specifies the working directory
```

Note that the line `aws ecs update-service --cluster discord-bot --service test-nfl-discord-bot --force-new-deployment` assumes your cluster is named `discord-bot` and your service is named `test-nfl-discord-bot`. Of course if you change these names you'll need to change this line too.

5. Cool cool cool, but what are all those curly braces with stuff between them? Like `${{ secrets.AWS_SECRET_ACCESS_KEY }}`? Well this is how we are going to set sensitive values without exposing them in our public repository, but still allow anyone with access to the repo (including automated workflows/service workers) to use them. 
![Screenshot 2023-11-13 at 5 04 13 PM](https://github.com/cis3296f23/project-04-nfldiscordbot/assets/73796086/724fba11-3d9a-4526-b7ea-debcbf3178b3)

In your repo, go to `Settings` > `Secrets and variables` > `Actions` and hit the `New repository secret` button. We'll need to make 4 secrets:
* AWS_ACCESS_KEY_ID
* AWS_SECRET_ACCESS_KEY
* AWS_ACCOUNT_ID
* BOT_TOKEN

The BOT_TOKEN you should already have, and you can copy/paste it here. But the AWS account info will need to be obtained from an active account. See step 6.

Note: Secrets set in a GitHub repository for GitHub Actions are accessible to authorized workflows within that repository. When triggered from the same repository, workflows can access those secrets. Admins on the repo have the ability to change the secrets. Anyone with collaborator access to this repository can use these secrets for actions.

6. More on the AWS account stuff... I recommend that you all create 1 shared AWS account for this project, or one of you can just use an account you already have, or one of you can create an account that you're comfortable with the team using for this deployment. Create a [free tier account](https://aws.amazon.com/free/?trk=78b916d7-7c94-4cab-98d9-0ce5e648dd5f&sc_channel=ps&ef_id=Cj0KCQiAr8eqBhD3ARIsAIe-buOm-HSK3MQVqWpPvg26heVBNA2pmDzLmKV8oHKubKE-0nEpBm0LZcMaAmBWEALw_wcB:G:s&s_kwcid=AL!4422!3!432339156162!e!!g!!aws%20sign%20up!9572385111!102212379327&all-free-tier.sort-by=item.additionalFields.SortRank&all-free-tier.sort-order=asc&awsf.Free%20Tier%20Types=*all&awsf.Free%20Tier%20Categories=*all). This can be super useful for your Capstone next semester, too!

Within your account, you'll need to generate an access key. In short, you'll go [here](https://us-east-1.console.aws.amazon.com/iam/home?region=us-east-1#/security_credentials?section=IAM_credentials), create one, and copy/paste the access ID and secret access key somewhere safe (and then into your secrets values in the GitHub repo). Follow [this link](https://aws.amazon.com/blogs/security/wheres-my-secret-access-key/) for more instructions. Your account ID doesn't necessarily need to be private, but I made it a secret anyway, so you'll need to copy/paste this too. 

7. Now that that's set up, we need to finish deploying our application. ECR = Elastic Container Registry and ECS = Elastic Container Service. We'll need to create an ECR repository, and then using ECS, we'll need to make a cluster, task definition, and service on Fargate. Basically, we'll create a repository to hold our docker images, then a service to deploy the latrst one according to our specifications. We'll reference this link https://docs.aws.amazon.com/AmazonECS/latest/userguide/create-service-console-v2.html#create-default-service. If those words sound like gibberish, then don't even worry about it right now. Let me know when you've got an account and I can help you set it up; once you've set it up, you won't have to touch it again (unless you start breaking stuff). For now you can just use my account.

You can check if it's working and look at the terminal output by looking at the log output. 
![Screenshot 2023-11-13 at 5 34 04 PM](https://github.com/cis3296f23/project-04-nfldiscordbot/assets/73796086/5656ddf4-8176-4ac8-afb1-215d699f94db)

8. Woohoo! Now your app is deployed and configured with an automatic CI/CD workflow for future deployments. 

