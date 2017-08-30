PREDICTD can also be used to impute missing data for new cell types that are not included in the Roadmap Epigenomics project. In this case, a user must pre-process their data to make signal p-value tracks and upload these data to S3 along with a file mapping filenames to cell type and assay names. Then, these data sets can be assembled into a single tensor data structure and added to the Roadmap Epigenomics tensor for imputation.

## Pre-processing data for PREDICTD

PREDICTD operates on -log10 p-value tracks according to the Roadmap Epigenomics pipeline ([see here](http://egg2.wustl.edu/roadmap/web_portal/processed_data.html)), so users should process their data into this format before trying to impute missing experiments. This can be done on a local computer or cloud instance depending on user preference. We provide an example script below, and this example uses [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml) for read alignment, [samtools](http://www.htslib.org/doc/samtools.html) for SAM/BAM file manipulation, and [MACS2](https://github.com/taoliu/MACS) for -log10 p-value signal generation.

```bash
#! /usr/bin/env bash

#align reads to hg19 genome
bowtie2 -x ~/proj/hnd-1_rnaseq/ref_data/hg19_just_base_chrs/hg19 -U ENCFF640MLX.fastq.gz,ENCFF767QVE.fastq.gz -S Fetal_Spinal_Cord_H3K36me3.sam
samtools view -Sbh Fetal_Spinal_Cord_H3K36me3.sam -o Fetal_Spinal_Cord_H3K36me3.bam 
rm Fetal_Spinal_Cord_H3K36me3.sam

#calculate the downsample fraction
readcount=`samtools view -F 4 -c Fetal_Spinal_Cord_H3K36me3.bam`
readfrac=`python -c "print(30000000.0/$readcount)"`

#only downsample if this fraction is less than 1
if [ `python -c "print(1 if $readfrac < 1.0 else 0)"` -eq 1 ]
then
    #subsample reads to ~30M and sort by read name
    samtools view -b -s 6.${readfrac#0.} -F 4 Fetal_Spinal_Cord_H3K36me3.bam | samtools sort - Fetal_Spinal_Cord_H3K36me3.sub30m.sorted
else
    samtools view -b -F 4 Fetal_Spinal_Cord_H3K36me3.bam | samtools sort - Fetal_Spinal_Cord_H3K36me3.sub30m.sorted
fi

#generate peak model
macs2 callpeak -t Fetal_Spinal_Cord_H3K36me3.sub30m.sorted.bam -c ../WCE/Fetal_Spinal_Cord_WCE.bam -n Fetal_Spinal_Cord_H3K36me3.sub30m --outdir=./ -B;

#compute signal p-value track
macs2 bdgcmp -t Fetal_Spinal_Cord_H3K36me3.sub30m_treat_pileup.bdg -c Fetal_Spinal_Cord_H3K36me3.sub30m_control_lambda.bdg -m ppois -o Fetal_Spinal_Cord_H3K36me3.sub30m.pvalue.bdg

#compress bdg
gzip Fetal_Spinal_Cord_H3K36me3.sub30m.pvalue.bdg

#upload to S3
aws s3 cp Fetal_Spinal_Cord_H3K36me3.sub30m.pvalue.bdg.gz s3://destination_bucket/predictd_input/Fetal_Spinal_Cord/H3K36me3/Fetal_Spinal_Cord_H3K36me3.pvalue.bdg.gz
```

Once all of the input data are processed and uploaded to an AWS S3 bucket, create a file mapping the S3 address to cell type name and assay name. For the example file in the sample bash code above, this file would read:
```
s3://destination_bucket/predictd_input/Fetal_Spinal_Cord/H3K36me3/Fetal_Spinal_Cord_H3K36me3.pvalue.bdg.gz 
   Fetal_Spinal_Cord    H3K36me3
```

## Running PREDICTD

1. Use ssh to access the AWS cluster on which you plan to run the demo. If you have not yet set up a cluster, see this tutorial first: [[Setting up a cluster]].

1. Navigate to the `/root/predictd` directory and run the `new_ct_demo.sh` script to start the demo. The script takes two positional arguments:  the S3 url to the file mapping data file urls to cell type/assay names, and the root S3 url for where the demo output should be written. Here's an example command line:

    ```bash
    cd /root/predictd
    ./new_ct_demo.sh s3://data-tdurham/fetalspinalcord_analysis/signal_files/fetal_spinal_cord_filemap.txt s3://output-bucket/path/to/output/dir
    ```

    This script will impute data for the "Fetal Spinal Cord" cell type, for which we downloaded the data for seven assays (DNase, H3K4me1, H3K4me3, H3K9me3, H3K27ac, H3K27me3, and H3K36me3), processed it with the pre-processing script displayed above, and uploaded to S3 in the `data-tdurham` bucket. The script will assemble the bedgraph files into a tensor data structure, add is smaller tensor to the larger Roadmap Epigenomics tensor, train a PREDICTD model, and output bigWig tracks for the "Fetal Spinal Cord" cell type. Users that wish to impute their own data may use this tutorial as a template.

1. View the generated tracks in the UCSC Genome Browser by downloading the `bigwigs/track_lines.txt` file from the results stored in S3, and then: 
    1. Navigate to the UCSC Genome Browser (human reference hg19) in your web browser
    1. Go to the page to add custom tracks (click the "add custom tracks" button under the browser view, or if there are already custom tracks loaded, click "manage custom tracks" and then "add custom tracks")
    1. Copy the contents of `track_lines.txt` into the "Paste URLs or data" box and click "Submit".
    1. Go back to the genome browser by clicking the "Go" button and navigate to one of the ENCODE Pilot Regions to see the data.