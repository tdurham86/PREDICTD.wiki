## Welcome

Welcome to the PREDICTD wiki! PREDICTD is a tensor decomposition model for imputing epigenomics maps. This wiki provides more detailed documentation about the PREDICTD code, as well as tutorials for setting up a cluster on Amazon Web Services, running PREDICTD to impute missing data in the Roadmap Epigenomics Consolidated data, and running PREDICTD to impute data for a novel cell type.

**Publication:** Durham T, Libbrecht M, Howbert J, Bilmes J, Noble W. PaRallel Epigenomics Data Imputation with Cloud-based Tensor Decomposition. 2017. https://doi.org/10.1101/123927.

To learn more about the resource requirements of PREDICTD, see [[this page|PREDICTD Resource Requirements]].

## Tutorials:

* [[Setting up a cluster]]
* [[Imputing missing experiments from Roadmap Epigenomics]]
* [[Imputing data for a new cell type]]

## Documentation:

The PREDICTD code base is a collection of Python scripts that are mostly run sequentially to assemble a data set, train one or more models, and generate the imputed output. The individual scripts are described in the links below, along with their usage and command line arguments.

### Scripts
* [[assemble_new_ct_datasets.py]]
* [[assembled_data_to_rdd.py]]
* [[cluster_set_up.py]]
* [[generate_folds.py]]
* [[impute_data.py]]
* [[quality_measures.py]]
* [[train_bags.py]]
* [[train_model.py]]
* [[upload_genome_file_in_parts.py]]

### Libraries
* [[predictd_lib.py]]
* [[s3_library.py]]

## Dependencies:

PREDICTD relies on a few other software products that come pre-installed on the AWS AMI, but that users will have to install themselves in other contexts. Below is a list of all of the dependencies for PREDICTD:

* [Python 2.7.*](https://www.python.org/)
* [Apache Spark](https://spark.apache.org/) version 1.6.0
    * Note: To run a Spark cluster on AWS we recommend using the [Spark EC2](https://github.com/amplab/spark-ec2) project, as described in the [[Setting up a cluster]] tutorial. However, it is also possible to use [AWS Elastic MapReduce (EMR)](https://aws.amazon.com/emr/) to set up the cluster.
* [bedGraphToBigWig](https://www.encodeproject.org/software/bedgraphtobigwig/) version 4
* [bedtools](http://bedtools.readthedocs.io/en/latest/content/installation.html) version 2.25.0
* [boto version 2.38.0](https://pypi.python.org/pypi/boto/2.38.0) *(for installations that use AWS S3 cloud storage)*
* [numpy](http://www.numpy.org/) version 1.10.4
* [plumbum](https://plumbum.readthedocs.io/en/latest/) version 1.6.3
* [pyspark version 1.6.0](https://spark.apache.org/docs/1.6.0/api/python/)
* [scikit-learn](http://scikit-learn.org/stable/) version 0.19.0
* [scipy](https://www.scipy.org/) version 0.17.0
* [smart_open](https://github.com/RaRe-Technologies/smart_open) version 1.4.0 *(for installations that use AWS S3 cloud storage)*
* [sparkpickle](https://github.com/src-d/sparkpickle) version 1.0.1

## Recommendations

There are other tips and pieces of software that are not required, but that can nevertheless make your experience using AWS and Spark easier and more useful. This section has some assorted suggestions:

* It is really helpful to have a client program to make it easier to browse S3 storage from a local machine, to manage smaller uploads/downloads, and to handle certain configuration tasks. A particularly nice client for Windows is called [CloudBerry Explorer](https://www.cloudberrylab.com/explorer/amazon-s3.aspx). It is well-designed, and has a free version that allows access to all of the most essential functionality with a more fully-featured version available for purchase.

* Computing in a distributed framework like Spark can make debugging difficult. To get a better idea of what code Spark is executing and what resources are being used on the cluster, make sure to look at the Spark console and the Ganglia cluster monitoring report. Both are available from specific ports on your cluster node (for Ganglia to be available after cluster initiation with `spark-ec2` you must have given `spark-ec2` the `--ganglia` option on the command line).
    * **Spark UI**: `http://public.DNS.of.your.instance:8080`
    * **Ganglia UI**: `http;//public.DNS.of.your.instance:5080/ganglia`
