## Description
The first step in assembling the tensor data structure for PREDICTD to model is to take the input data in [bedGraph](https://genome.ucsc.edu/goldenpath/help/bedgraph.html) format, bin the signal into 25 bp windows genome-wide, and then compile the value of each data file at each 25 bp window into a single bedgraph file. This large file is later read line-by-line to generate the tensor slices at each genomic window.

## Usage and Options

```
usage: assemble_new_ct_datasets.py [-h] [--file_map FILE_MAP]
                                   [--working_dir WORKING_DIR]
                                   [--windows_file WINDOWS_FILE]
                                   [--procnum PROCNUM]

optional arguments:
  -h, --help            show this help message and exit
  --file_map FILE_MAP   A space-delimited file with three columns: 1) the S3
                        URI for a data file in bedgraph format, 2) the name of
                        the cell type for this file, and 3) the name of the
                        assay for this file.
  --working_dir WORKING_DIR
                        The directory to which intermediate files should be
                        written. Ensure that its storage capacity is about
                        twice as large as the size of the total input data
                        pointed to by the --file_map option. [default:
                        /root/predictd]
  --windows_file WINDOWS_FILE
                        The S3 URI to a bed file containing the genomic
                        windows on which PREDICTD will operate. [default: s3
                        ://encodeimputation-
                        alldata/25bp/hg19.25bp.windows.bed.gz]
  --procnum PROCNUM     The number of bedgraph assembly jobs that should run
                        in parallel. This number should generally be equal to
                        the number of CPUs available on the host machine.
                        [default: 4]
```