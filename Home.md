In this tutorial, we will cover some basic techniques in using the AmazonDynamoDBClient in the AWS SDK for Java to interact with the DynamoDB service. This tutorial requires you to create a DynamoDB table with a partition key (hash, S) and a range key (sort, N). The source code used in this tutorial is available in the code repo.

(1) Launch an EC2 instance with the *Ubuntu Server 18.04 LTS (HVM), SSD Volume Type* AMI.

(2) SSH into the EC2 instance to install OpenJDK and git, then clone the DDB_Tutorials repo.

~~~~
sudo apt update
sudo apt install openjdk-8-jdk git
git clone https://github.com/qyjohn/DDB_Tutorials
~~~~

(3) Download and configure AWS SDK for Java.

~~~~
wget https://sdk-for-java.amazonwebservices.com/latest/aws-java-sdk.zip
~~~~