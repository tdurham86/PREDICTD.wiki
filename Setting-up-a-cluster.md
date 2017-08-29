
1. Ensure that you have an account for Amazon Web Services (AWS), a Simple Storage Service (S3) bucket to store PREDICTD input/output, and access/secret access keys for your account. If you have already done this, go to step 2.
    1. Make an AWS account. [See here.](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/) We also recommend that you review the different security credentials available for your account [here](http://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html). PREDICTD relies in particular on the [AWS account access keys](http://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys) and the [key-pairs](http://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#key-pairs).
    1. Save your AWS account access key, and secret access key. [See here.](http://docs.aws.amazon.com/general/latest/gr/managing-aws-access-keys.html)
    1. Set up a Simple Storage Service (S3) bucket in the US West (Oregon) region. [See here.](http://docs.aws.amazon.com/AmazonS3/latest/gsg/CreatingABucket.html) 

1. If you do not already have a key pair, create one to use when logging into AWS Elastic Compute Cloud (EC2) instances on the cloud. For more information on key pairs and how to generate one for use with EC2, [see here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html#having-ec2-create-your-key-pair).

1. Use the AWS Management Console to make a small AWS Elastic Compute Cloud (EC2) spot instance to use for starting the cluster. Spot instances are significantly cheaper than on-demand instances, but their availability is dependent on the demand for that instance type. See a guide for starting spot instances [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-requests.html).
    * The m3.medium instance type works well.
    * Use the PREDICTD Amazon Machine Image (AMI). Search using the term "PREDICTD" or the AMI ID ami-fb5ec09b.
    * Be sure to select the key pair you previously generated.


Create a small Elastic Compute Cloud (EC2) instance like m3.medium (using a spot instance will make it cheaper). Search for and select the PREDICTD Amazon Machine Image (AMI, id=ami-fb5ec09b) when you have the option.

Once the instance is ready, ssh to it using its public DNS address (available on the EC2 browser console). The command on linux should look like

ssh -i /path/to/EC2_key.pem root@ec2-*-*-*-*.us-west-2.compute.amazonaws.com
You should also generate an EC2 key pair and put it on the new EC2 instance. See AWS instructions here for generating a key pair. You can put it on the EC2 node with a call to scp from your local computer like so:

scp -i /path/to/EC2_key.pem /path/to/EC2_key.pem root@ec2-*-*-*-*.us-west-2.compute.amazonaws.com:/root/.ssh/
Now, start up the cluster with a command line like the following. We recommend using a m4.xlarge instance for the head node, and a x1.16xlarge instance for the worker node. Always use spot instances for the workers by setting the --spot-price parameter, as this can save up to 90% on the cost of the workers.

/root/spark-ec2/spark-ec2 --key-pair=<EC2_keypair_name> --identity-file=/root/.ssh/<EC2_keypair_name>.pem --region=us-west-2 --ami=ami-fb5ec09b --master-instance-type=m4.xlarge --instance-type=x1.16xlarge --spot-price=2.00 --slaves=1 --spark-version=1.6.0 --hadoop-major-version=yarn --copy-aws-credentials --ganglia launch predictd-demo
When it asks whether to reformat HDFS, say "yes". There are additional options for configuring the way the cluster is set up. See the spark-ec2 documentation for more info on the options. This will create two new instances in your AWS management console, one called predictd-demo-master (the head node of the cluster) and the other called predictd-demo-slave (the worker node of the cluster).

SSH to the predictd-demo-master machine to configure Spark and run the demo.

SSH to the predictd-demo-master instance. As you did for the node that you used to set up the cluster, check the EC2 console in the browser for the public DNS address and login as the "root" user:

ssh -i /path/to/EC2_key.pem root@ec2-*-*-*-*.us-west-2.compute.amazonaws.com
Go to the /root/spark/conf directory and edit the spark-defaults.conf file to delete the first line (spark.executor.memory) and include the following lines (just copy and paste):

#The number of executors to run on the cluster (usually set to the 
#number of available worker node cores divided by the cores per executor,
#specified in the spark.executor.cores parameter below.
spark.executor.instances 16

#The number of cores that should be accessible for each executor. A single executor
#can run multiple jobs in parallel, but must exist on a single machine. I have found
#that using 4 cores per executor works well.
spark.executor.cores 4

#The amount of memory available to each executor. Usually works to set this to the
#total available worker memory divided by the number of executors, with two GB or so
#subtracted to allow some overhead.
spark.executor.memory 54g

#The number of cores to use on the driver program, which runs on the master node.
spark.driver.cores 2

#The amount of memory the driver program can use on the master node.
spark.driver.memory 12g

#Related to the amount of memory available to the driver; I have found it
#helpful to keep this value pretty close to the spark.driver.memory value.
spark.driver.maxResultSize 10g
The spark-defaults.conf file contains parameters describing the allocation of resources and the behavior of the Spark distributed processing engine. The values shown here assume that the cluster contains a m4.xlarge master node and a single x1.16xlarge worker node. If you run different instance types or different numbers of instances you may have to adjust these values to fit the new cluster resources.

Edit the first line of the spark-env.sh file that sets the SPARK_LOCAL_DIRS environment variable to read:

export SPARK_LOCAL_DIRS="/data/spark"
This is the directory where Spark will write temporary files associated with the jobs that are running. The PREDICTD AMI comes with a 500 GB EBS drive that is mounted under /data, and we recommend that you specify a subdirectory on this drive.

Set your S3 access key information as environment variables.

export AWS_ACCESS_KEY_ID=<AWS_ACCESS>
export AWS_SECRET_ACCESS_KEY=<AWS_SECRET> 
Configure your connection to S3 by running the following command and providing it with your access key id and secret access key:

aws configure
When it asks for a region, put us-west-2, and when it asks for a default output format just leave that blank.

Now, to propagate these configuration changes throughout the cluster run the following commands in order:

/root/spark/sbin/stop-all.sh
/root/spark-ec2/copy-dir /root/.aws
/root/spark-ec2/copy-dir /root/spark/conf
/root/spark/sbin/start-all.sh
Make sure you have an S3 bucket in which to store the PREDICTD output. You can easily create buckets using the browser-based S3 console.