## Description:
Once the input data files are assembled into a single bedGraph file, that bedGraph file must be uploaded to S3 storage for access by the cluster. This file can be very large and ungainly, and so it is split up into parts of approximately equal size to make it more manageable. Each part shares the same root name that is appended with an index number to distinguish one from another. In addition, a `data_idx.pickle` file is generated for the data. This file maps cell type/assay pairs with input data to coordinates in the tensor. It contains a Python `dict` that maps experiment names to tuples of information about the experiment. The critical indices of these tuples are the first, second, and last, which contain the cell type name of that experiment, the assay name, and the *(x,y)* coordinate of that experiment in the cell type by assay plane of the tensor, respectively.

## Usage and Options:
```
usage: upload_genome_file_in_parts.py [-h] [--input_bdg INPUT_BDG]
                                      [--out_url_base OUT_URL_BASE]
                                      [--lines_per_file LINES_PER_FILE]

optional arguments:
  -h, --help            show this help message and exit
  --input_bdg INPUT_BDG
                        Local gzipped bedgraph file that is the output of
                        assemble_new_ct_datasets.py
  --out_url_base OUT_URL_BASE
                        The root S3 URI (including the root of the file
                        basename) to which the assembled data parts should be
                        written.
  --lines_per_file LINES_PER_FILE
                        The number of lines from the assembled data that
                        should be put into a single uploaded part. This
                        controls the number of parts and their size. [default:
                        1000000]
```