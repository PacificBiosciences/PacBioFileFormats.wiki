# BAM file creation

_This section assumes you have the 3.0 SMRTanalysis stack installed_

## Building a basecalls BAM file (no alignments)
For each run, the PacBio RS gives you three "bax.h5" output files.  Use `bax2bam` to get them into a one BAM file:

    bax2bam m.1.bax.h5 m.2.bax.h5 m.3.bax.h5

(output will be `m.subreads.bam`)

## Aligning a basecalls BAM file to build an aligned BAM File

## Indexing a BAM file

The standard SAMtools BAM index file (extention `bam.bai`) allows fast range queries in aligned BAM files.  It's not particularly useful for unaligned ("basecalls") BAM files.

    samtools index m.aligned_subreads.bam

(will create `m.aligned_subreads.bam.bai`)

The *PacBio BAM index* file (extension `bam.pbi`) contains a table of semantic information about each read and its alignment (if applicable).  It's only necessary for some PacBio workflows---but even for those where it's not necessary, it can make analysis faster.

    pbindex m.subreads.bam             # creates "m.subreads.bam.pbi"
    pbindex m.aligned_subreads.bam     # creates "m.aligned_subreads.bam.pbi"

# BAM file manipulation

## A note on PacBio's "dataset" concept

## A note on SAMtools and bamtools

## Merging

## Filtering

## Splitting

