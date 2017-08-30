## Description
PREDICTD requires the data to be split into training, validation, and test sets. This script will take a matrix of experiments in the format of the `data_idx.pickle` file produced during data assembly, and it will try to split the available data sets across disjoint sets such that each set has balanced representation of all cell types and assays. This helps to ensure that there are not certain test sets that contain a disproportionate number of examples of a particular cell type or assay.

Note: Bill Noble is the author of the original code to make these splits.

## Usage and Options
```
usage: generate_folds.py [-h]
                         [--test_fold_data_idx_url TEST_FOLD_DATA_IDX_URL]
                         [--num_test_folds NUM_TEST_FOLDS]
                         [--num_valid_folds NUM_VALID_FOLDS]
                         [--num_tries NUM_TRIES]
                         data_idx_url

positional arguments:
  data_idx_url          The S3 URI to a data_idx.pickle file listing the
                        observed data sets in the cell type/assay plane of the
                        tensor.

optional arguments:
  -h, --help            show this help message and exit
  --test_fold_data_idx_url TEST_FOLD_DATA_IDX_URL
                        Optionally provide an S3 URI to another
                        data_idx.pickle file to identify a particular subset
                        of experiments that should be in the test set. If this
                        option is provided then only one test set is
                        generated, and any value specified for
                        --num_test_folds is ignored.
  --num_test_folds NUM_TEST_FOLDS
                        The number of test sets to generate. [default: 5]
  --num_valid_folds NUM_VALID_FOLDS
                        The number of validation sets to generate per test
                        set. [default: 8]
  --num_tries NUM_TRIES
                        The number of splits to try when searching for the
                        most balanced possible distribution of experiments
                        across the requested number of test or validation
                        sets. [default: 10000]
```