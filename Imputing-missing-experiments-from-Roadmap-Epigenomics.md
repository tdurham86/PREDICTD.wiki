This tutorial will show the steps required to run the PREDICTD demo script, which will train a single model on the Roadmap Epigenomics data tensor from the PREDICTD publication.

1. Use ssh to access the AWS cluster on which you plan to run the demo. If you have not yet set up a cluster, see this tutorial first: [[Setting up a cluster]].

1. Navigate to the `/root/predictd` directory and run the `run_demo.sh` script to start the demo. The script takes a single positional argument: the root S3 url for where the demo output should be written. Here's an example command line:

    ```bash
    cd /root/predictd
    ./run_demo.sh s3://output-bucket/path/to/output/dir
    ```

    This script will call the `impute_roadmap_consolidated.py` PREDICTD script, which will access the Epigenomics Roadmap data in a publicly-accessible S3 bucket and train a model based on the first test split and first validation split from our published experiments. After training the model on the ENCODE Pilot Regions, it will save the model parameters and some imputed and observed data tracks covering the ENCODE Pilot Regions for the "H1 Cell Line" cell type to S3 in the bucket and root key that you specified on the command line.

1. View the generated tracks in the UCSC Genome Browser by downloading the `bigwigs/track_lines.txt` file from the results stored in S3, and then: 
    1. Navigate to the UCSC Genome Browser (human reference hg19) in your web browser
    1. Go to the page to add custom tracks (click the "add custom tracks" button under the browser view, or if there are already custom tracks loaded, click "manage custom tracks" and then "add custom tracks")
    1. Copy the contents of `track_lines.txt` into the "Paste URLs or data" box and click "Submit".
    1. Go back to the genome browser by clicking the "Go" button and navigate to one of the ENCODE Pilot Regions to see the data.