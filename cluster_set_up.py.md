## Description
After a Spark cluster has been set up with the `spark-ec2` command, there are still a few configuration steps that are necessary for PREDICTD to function well. This script automates the configuration of the `aws` command line utility to use the correct access key and secret access key for the user's S3 account, the modification of the Spark configuration to match the available resources of the slave node and the location of the Spark output directory, and propagating these configuration changes to the slave node(s).

## Usage and Options
```
usage: cluster_set_up.py [-h] [--aws_access_key AWS_ACCESS_KEY]
                         [--aws_secret_access_key AWS_SECRET_ACCESS_KEY]
                         [--default_region DEFAULT_REGION]
                         [--slave_type SLAVE_TYPE]

optional arguments:
  -h, --help            show this help message and exit
  --aws_access_key AWS_ACCESS_KEY
                        The access key for the user's AWS account. This
                        enables PREDICTD scripts to read and write to the
                        user's S3 account.
  --aws_secret_access_key AWS_SECRET_ACCESS_KEY
                        The secret access key for the user's AWS account. This
                        enables PREDICTD scripts to read and write to the
                        user's S3 account.
  --default_region DEFAULT_REGION
                        The default region for the aws command line utility to
                        use. [default: us-west-2]
  --slave_type SLAVE_TYPE
                        The name of the instance type used as the slave
                        node(s) on the Spark cluster. Allowable instance types
                        are: r3.8xlarge, r4.8xlarge, and x1.16xlarge.
                        [default: r3.8xlarge]
```