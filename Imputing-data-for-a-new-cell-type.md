PREDICTD can also be used to impute missing data for new cell types that are not included in the Roadmap Epigenomics project. In this case, a user must pre-process their data to make signal p-value tracks and upload these data to S3 along with a file mapping filenames to cell type and assay names. Then, these data sets can be assembled into a single tensor data structure and added to the Roadmap Epigenomics tensor for imputation.

**Pre-processing data for PREDICTD**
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

