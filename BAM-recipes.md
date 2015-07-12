# BAM file creation

## Building a basecalls BAM file (no alignments)
For each run, the PacBio RS gives you three "bax.h5" output files.  Use `bax2bam` to get them into a one BAM file:

    bax2bam m.1.bax.h5 m.2.bax.h5 m.3.bax.h5

(output will be `m.subreads.bam`)

## Aligning a basecalls BAM file to build an aligned BAM File

## Indexing a BAM file


# BAM file manipulation

## A note on PacBio's "dataset" concept

## A note on SAMtools and bamtools

## Merging

## Filtering

## Splitting


