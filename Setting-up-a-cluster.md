## Set Up AWS Account (If You Don't Already Have One)

1. Ensure that you have an account for Amazon Web Services (AWS), a Simple Storage Service (S3) bucket to store PREDICTD input/output, and access/secret access keys for your account. If you have already done this, go to step 2.
    1. Make an AWS account. [See here.](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/) We also recommend that you review the different security credentials available for your account [here](http://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html). PREDICTD relies in particular on the [AWS account access keys](http://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys) and the [key-pairs](http://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#key-pairs).
    1. Save your AWS account access key, and secret access key. [See here.](http://docs.aws.amazon.com/general/latest/gr/managing-aws-access-keys.html)
    1. Set up a Simple Storage Service (S3) bucket in the US West (Oregon) region. [See here.](http://docs.aws.amazon.com/AmazonS3/latest/gsg/CreatingABucket.html) 

1. If you do not already have a key pair, create one to use when logging into AWS Elastic Compute Cloud (EC2) instances on the cloud. For more information on key pairs and how to generate one for use with EC2, [see here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html#having-ec2-create-your-key-pair).

## Start Cluster Set Up

1. Use the AWS Management Console to make a small AWS Elastic Compute Cloud (EC2) spot instance to use for starting the cluster. Spot instances are significantly cheaper than on-demand instances, but their availability is dependent on the demand for that instance type and AWS can terminate them at any time. See a guide for starting spot instances [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-requests.html).
    * The m3.medium instance type works well.
    * Use the PREDICTD Amazon Machine Image (AMI). Search using the term "PREDICTD" or the AMI ID: ami-e7b5439f.
    * On the "Configure" page, be sure to select the key pair you previously generated so that you can log into the instance once it starts up.

1. Once the instance is ready, copy your key pair to the EC2 node with a call to scp from your local computer like so:

    ```bash
    scp -i /path/to/EC2_key.pem /path/to/EC2_key.pem root@ec2-*-*-*-*.us-west-2.compute.amazonaws.com:/root/.ssh/
    ```

    This key pair will also provide access credentials to the cluster you are about to set up.

1. Next, ssh to the newly created node using its public DNS address (see AWS documentation [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)). The command on linux should look something like this:

    ```bash
    ssh -i /path/to/EC2_key.pem root@ec2-*-*-*-*.us-west-2.compute.amazonaws.com
    ```

1. Start up the cluster with a command line like the following. We recommend using a m4.xlarge instance for the head node, and a r3.8xlarge instance for the worker node. Always use spot instances for the workers by setting the --spot-price parameter, as this can save up to 90% on the cost of the workers. The head node will always be an on-demand instance, and it will never be terminated automatically or without warning by AWS. Always remember to terminate your cluster nodes once you are done with them to avoid being charged for idle instances.

    ```bash
    /root/spark-ec2/spark-ec2 --key-pair=<EC2_keypair_name> --identity-file=/root/.ssh/<EC2_keypair_name>.pem --region=us-west-2 --ami=ami-e7b5439f --master-instance-type=m4.xlarge --instance-type=r3.8xlarge --spot-price=2.00 --slaves=1 --spark-version=1.6.0 --hadoop-major-version=yarn --copy-aws-credentials --ganglia launch predictd-demo
    ```

    When it asks whether to reformat HDFS, say "yes". This will create two new instances in your AWS management console, one called predictd-demo-master (the head node of the cluster) and the other called predictd-demo-slave (the worker node of the cluster).

1. Last, use ssh to access the predictd-demo-master machine in the same way as you did to the current node (just change the url that you are connecting to) to finalize cluster set-up. Have your AWS account access key and secret access key handy and run the following command:

    ```bash
    python /root/predictd/cluster_set_up.py --aws_access_key=<YOUR_ACCESS_KEY> --aws_secret_access_key=<YOUR_SECRET_ACCESS_KEY> --default_region=us-west-2 --slave_type=r3.8xlarge
    ```

    This script will configure access to S3, configure Spark to match the available resources on the cluster, and then restart Spark. You are now ready to use PREDICTD!
