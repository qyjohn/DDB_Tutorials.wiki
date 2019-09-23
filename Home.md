In this tutorial, we will cover some basic techniques in using the AmazonDynamoDBClient in the AWS SDK for Java to interact with the DynamoDB service. This tutorial requires you to create a DynamoDB table with a partition key (hash, S) and a range key (sort, N). The source code used in this tutorial is available in the code repo.

To get started, please prepare the following test environment:

(1a) Launch an EC2 instance with the **Amazon Linux 2 AMI (HVM), SSD Volume Type** AMI. you need to attach an IAM with DynamoDB access to the EC2 instance. SSH into the EC2 instance to install OpenJDK and git, then clone the DDB_Tutorials repo.

~~~~
cd ~
sudo yum install java-1.8.0-openjdk-devel git
git clone https://github.com/qyjohn/DDB_Tutorials
~~~~

(1b) Launch an EC2 instance with the **Ubuntu Server 18.04 LTS (HVM), SSD Volume Type** AMI. You need to attach an IAM role with DynamoDB access to the EC2 instance. SSH into the EC2 instance to install OpenJDK and git, then clone the DDB_Tutorials repo.

~~~~
cd ~
sudo apt update
sudo apt install openjdk-8-jdk git unzip
git clone https://github.com/qyjohn/DDB_Tutorials
~~~~

(2) Download and configure AWS SDK for Java. Note that you might get a different version number. 

~~~~
cd ~
wget https://sdk-for-java.amazonwebservices.com/latest/aws-java-sdk.zip
unzip aws-java-sdk.zip
mkdir JARS
cd JARS
cp ~/aws-java-sdk-1.11.636/lib/aws-java-sdk-1.11.636.jar .
cp ~/aws-java-sdk-1.11.636/third-party/lib/*.jar .
export CLASSPATH=~/JARS/*:.
~~~~

Edit configuration file **~/.bash_profile**, with the following line:

~~~~
export CLASSPATH=~/JARS/*:.
~~~~

(3) Download log4j.

~~~~
cd ~
wget http://apache.mirror.serversaustralia.com.au/logging/log4j/1.2.17/log4j-1.2.17.tar.gz
tar zxvf log4j-1.2.17.tar.gz
cp ~/apache-log4j-1.2.17/log4j-1.2.17.jar ~/JARS/
~~~~

(4) Now you can move forward with the rest of this tutorial.