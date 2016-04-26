# BAM file creation

_This page assumes you have the 3.0 SMRTanalysis stack installed_.  There is no other supported way to build BAM files according to our requirements.  So, for example, if you do not have `bax2bam` available, there is no other supported way to build a compliant BAM file adhering to our requirements.

## Building a basecalls BAM file (no alignments)
For each run, the PacBio RS gives you three "bax.h5" output files.  Use `bax2bam` to get them into a one BAM file:

```shell
$ bax2bam m.1.bax.h5 m.2.bax.h5 m.3.bax.h5
```
(output will be `m.subreads.bam`)


## Aligning a basecalls BAM file to build an aligned BAM File

BLASR can now output BAM directly. 

```shell
#            {INPUT}           {REFERENCE}            {OUTPUT}
$ blasr m.subreads.bam ecoliK12_strain5.fasta -out m.aligned_subreads.bam -bam # other options e.g., -nproc 8 ...
```

It is still recommended to use `pbalign` (for now at least), which wraps the BLASR calls.  **Note that the input BAM file must have been constructed using `bax2bam` (for RS data) or be the output of a Sequel instrument---there is no other supported means to construct BAM files complying with our specifications.**

```shell
#            {INPUT}           {REFERENCE}            {OUTPUT}
$ pbalign m.subreads.bam ecoliK12_strain5.fasta m.aligned_subreads.bam 
```

`pbalign` is nice because it will sort and index your output BAM automatically.  Here are some
options you might want to use with `pbalign`:
    
```shell
#         {#threads}              {options to pass through to BLASR}
$ pbalign --nproc 16 --algorithmOptions="-minRawSubreadScore 800 -bestn 1" \
>   m.subreads.bam ecoliK12_strain5.fasta m.aligned_subreads.bam 
```

## Indexing a BAM file

The standard SAMtools BAM index file (extention `bam.bai`) allows fast range queries in aligned BAM files.  It's not particularly useful for unaligned ("basecalls") BAM files.

```shell
$ samtools index m.aligned_subreads.bam
```
(will create `m.aligned_subreads.bam.bai`)

The *PacBio BAM index* file (extension `bam.pbi`) contains a table of semantic information about each read and its alignment (if applicable).  It's only necessary for some PacBio workflows---but even for those where it's not necessary, it can make analysis faster.

```shell
$ pbindex m.subreads.bam             # creates "m.subreads.bam.pbi"
$ pbindex m.aligned_subreads.bam     # creates "m.aligned_subreads.bam.pbi"
```

# BAM file manipulation

## A note on PacBio's "dataset" concept
Manually slicing and dicing large data files is very expensive in I/O and even CPU.  In the 3.0 SMRTanalysis release, PacBio software relies more on *implicit* slicing and dicing, mediated by the *DataSet* abstraction, wherein the split/merge/demultiplex operations needed to run an analysis are represented implicitly in an XML format. These implicit instructions are then used to inform an analysis application of *which read records* it should use in its analysis.  The effect is the same as if the explict (and heavyweight) split/merge/demultiplex operations had been performed, but the resource usage will typically be much less.

Nonetheless, there are still use cases for manually sawing a BAM file into pieces, or concatenating BAM files...  So here are a few recipes. 

## A note on SAMtools and bamtools

SAMtools sometimes poses challenges with PacBio BAM files.  In particular, when merging BAM files, SAMtools output does not include all of the read groups found in the input files.  Additionally, SAMtools does not respect the ``@HD::pb`` tag we use to indicate our version of the BAM spec---SAMtools operations will sometimes omit it in output, rendering the output file invalid.

bamtools is a great alternative to SAMtools, and it preserves the semantics we expect, so most of our instructions will focus on bamtools.


## Merging
Using bamtools a list of subread files contained in a fofn can be converted to a single bam file.
```shell
$ bamtools merge -list subreadBamFiles.fofn -out subreads.bam
```

## Filtering

Example For Barcode #1:
```shell
$ samtools view -h INPUT_FILE  |  egrep '^@|bc:B:S,0,0'  |  samtools view -bS - > OUTPUT_FILE
```

Breaking it down:
```
samtools view -h INPUT_FILE
```
Read and decompress the file into an easy-to-read text file

```
egrep '^@|bc:B:S,0,0'
```
The "^@" captures all of the header lines, while the the part after the "|" is the barcode tag we expect - the last two numbers are the expected barcode Id's.
Since the numbers are zero indexed, and always reported in pairs, 1--1 is recorded as "0,0".  Similarly asymmetric pair 42--43 would be "bc:B:S,41,42"

```
samtools view -bS -
```
Read the lines of text give, and convert them back into the compressed binary form our tools use.
NOTE: The dash-character at the end of the command is required, as this directs samtools to read from the STDIN stream instead of a file.  

```shell
"> OUTPUT_FILE"
```
Direct the newly formatted data to the desired file.

## Barcode splitting for command-line analysis

We can use the [dataset abstraction](http://pacificbiosciences.github.io/pbcore/pbcore.io.dataset.html) to generate different input xml files for each barcode in a dataset, which can then be passed to other tools as desired.  No new BAM files are created in the splitting, just the xml files.  We start with the converted but not yet barcoded `m.subreads.bam` and `m.scraps.bam` from above and add barcodes using bam2bam:

```
$ bam2bam --barcodes pacbio_barcoded_adapters.fasta -o m.barcoded m.subreads.bam m.scraps.bam
```

Create a dataset for the barcoded subreadset:

```
$ dataset create --type SubreadSet --name mySubreadSet m.barcoded.subreadset.xml m.barcoded.subreads.bam 
```
Now we use the `dataset split` tool to generate a subreadset xml for each barcode:

```
$ dataset split --barcodes m.barcoded.subreadset.xml 
```

The output is a chunk for each barcode, which we can see in the xml files, where the numbers are indexes into the barcode.fasta file used to label the barcodes:

```
...
    <Filters>
        <Filter>
            <pbbase:Properties>
                <pbbase:Property Name="bc" Operator="=" Value="[26, 26]"/>
            </pbbase:Properties>
        </Filter>
    </Filters>
...
```
To align, pass each xml to pbalign (or ccs, ...):

```
$ inXml=m.barcoded.chunk0.subreadset.xml
$ outXml=m.barcoded.chunk0.alignmentset.xml
$ pbalign $inXml  myReference.fasta $outXml
```

