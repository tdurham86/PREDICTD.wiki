## Description:
After a model is trained, it can be useful to calculate different quality measures, particularly on held out test set data, to assess how well the imputation performed. This script will take in observed and imputed data and calculate the quality measures used in the PREDICTD publication on the ENCODE Pilot Regions and, optionally, also the non-coding human accelerated regions. Note that the peak recovery measure, CatchPeakObs, can currently only be calculated for Roadmap Epigenomics experiments because it must have a called peaks file to refer to.

## Usage and Options:
```
usage: quality_measures.py [-h] [--alternative_imputed ALTERNATIVE_IMPUTED]
                           [--data_idx_url DATA_IDX_URL]
                           [--working_dir WORKING_DIR] [--fold_idx FOLD_IDX]
                           [--fold_name FOLD_NAME] [--out_name OUT_NAME]
                           [--num_procs NUM_PROCS] [--only_encodePilots]
                           data_glob imputed_glob

positional arguments:
  data_glob             The S3 URI to the observed data RDD parts, with
                        appropriate Unix wildcard characters to specify all
                        RDD parts in one string.
  imputed_glob          The S3 URI to the imputed data RDD parts, with
                        appropriate Unix wildcard characters to specify all
                        RDD parts in one string.

optional arguments:
  -h, --help            show this help message and exit
  --alternative_imputed ALTERNATIVE_IMPUTED
                        In the case of three-way comparisons, specify S3 URI
                        to parts of another imputed or observed data RDD, with
                        appropriate Unix wildcard characters to specify all
                        RDD parts in one string.
  --data_idx_url DATA_IDX_URL
                        S3 URI to the data_idx.pickle file for these
                        imputed/observed data. [default: s3
                        ://encodeimputation-alldata/25bp/data_idx.pickle]
  --working_dir WORKING_DIR
                        The local directory to use as a workspace for
                        computing the quality measures. [default:
                        /data/peak_pr]
  --fold_idx FOLD_IDX   The index of the test set specifying the experiments
                        on which the quality measures should be calculated.
                        [default: 0]
  --fold_name FOLD_NAME
                        The basename of the file specifying the test subsets
                        to use. [default: folds.5.8.pickle]
  --out_name OUT_NAME   The base filename for the quality measures output.
                        [default:
                        'metrics_fold{!s}.out'.format(args.fold_idx)]
  --num_procs NUM_PROCS
                        The number of processes to use when reading in the
                        observed and imputed data. If multiple cores are
                        available, setting this option > 1 can speed up data
                        loading. [default: 1]
  --only_encodePilots   If set, calculate quality measures only over the
                        ENCODE Pilot Regions, even if the RDD elements include
                        the non-coding human accelerated regions as well.
```