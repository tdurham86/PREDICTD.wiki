## Description
After the assembled data has been uploaded to S3, the final step before it can be used for training a PREDICTD model is to convert the bedgraph file into a Spark Resilient Distributed Dataset (RDD) so that it can be read in by Apache Spark and distributed across the cluster. This script reads in each line of the assembled data, creates a compressed sparse row matrix representation of it with `scipy.sparse.csr_matrix`, transforms the data values using the inverse hyperbolic sine function for variance stabilization, and adds this matrix to the RDD keyed by the chromosome and start coordinate of the corresponding genomic window.

## Usage and Options
```
usage: assembled_data_to_rdd.py [-h]
                                [--data_parts_url_base DATA_PARTS_URL_BASE]
                                [--coords_bed COORDS_BED] [--out_url OUT_URL]

optional arguments:
  -h, --help            show this help message and exit
  --data_parts_url_base DATA_PARTS_URL_BASE
                        The S3 URI of the base name for the parts of the
                        uploaded assembled bedgraph.
  --coords_bed COORDS_BED
                        A bed file describing the subset of regions that
                        should be included in the RDD for training the model.
                        Typically this will be about 1% of the genome (e.g.
                        the ENCODE Pilot Regions), and each model will train
                        on on a random 10% of this subset. [default: s3
                        ://encodeimputation-alldata/25bp/hars_with_encodePilot
                        s.25bp.windows.bed.gz]
  --out_url OUT_URL     The S3 URI to which the RDD should be written. This is
                        the URI that will be used to refer to this RDD when
                        running the PREDICTD model.
```