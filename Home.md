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
