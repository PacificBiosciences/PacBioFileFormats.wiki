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

Older versions of SAMtools posed challenges with PacBio BAM files.  In particular, when merging BAM files, SAMtools output  formerly did not include all of the read groups found in the input files, and it omitted the ``@HD::pb`` tag we use to indicate our version of the BAM spec from output (even when present in input).  _These issues seem to be resolved in more recent versions of samtools_.

bamtools is a great alternative to SAMtools, and it preserves the semantics we expect, so most of our instructions will focus on bamtools.


## Merging
Using bamtools a list of subread files contained in a fofn can be converted to a single bam file.
```shell
$ bamtools merge -list subreadBamFiles.fofn -out subreads.bam
```

## Filtering by Barcode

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

**See below for instructions on how to demultiplex BAM files using the dataset abstraction.  If you are a beta tester of version 3.0.4, please make use of the instructions above for manually splitting PacBio barcoded BAM files.

## Barcode splitting for command-line analysis (SMRT Analysis v3.1)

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
One downside to using `dataset split` is that the names of the output file will not necessarily correspond with the ID of the barcode. In the example above the XML file which has barcode value of 26 may actually be named something like `m.barcoded.chunk0.subreadset.xml`. However it is possible to use `dataset filter` directly and get the same result:

```
# note the output name is directly specified as is the barcode value
$ dataset filter m.barcoded.subreadset.xml barcode_26.xml "bc=[26,26]"
```

To align, pass each xml to pbalign (or ccs, ...):

```
$ inXml=m.barcoded.chunk0.subreadset.xml
$ outXml=m.barcoded.chunk0.alignmentset.xml
$ pbalign $inXml myReference.fasta $outXml
```
Alternatively, it is also possible to generate alignments or CCS consensuses on an entire input dataset with barcodes and split the result file using the same tools.  The key step is to run the barcode tagging step before other analyses:

```
$ bam2bam --barcodes pacbio_barcoded_adapters.fasta -o m.barcoded m.subreads.bam m.scraps.bam
$ dataset create --type SubreadSet --name mySubreadSet m.barcoded.subreadset.xml m.barcoded.subreads.bam
$ pbalign m.barcoded.subreadset.xml myReference.fasta m.barcoded.alignmentset.xml
$ dataset split --barcodes m.barcoded.alignmentset.xml
```
Variant calls versus a reference can be called on pbalign outputs using `arrow`, or fastx files of various outputs can be generated following the steps below.

Finally, if desired, we can generate a demultiplexed BAM file for each barcode using `dataset consolidate` (This will also work on unaligned BAM files in exactly the same way).

```
$ dataset consolidate m.barcoded.alignmentset.chunk0.xml barcode0.bam barcode0.xml
```

## Subreads bam to fasta/q
A bam file containing subreads can be converted directly to a fasta/q file
```
$ bamtools convert -format fasta -in m.subreads.bam -out m.subreads.fasta
$ bamtools convert -format fastq -in m.subreads.bam -out m.subreads.fastq
```
Or it is possible to include filtering for subread length and/or read quality values:
```
$ bamtools filter -length ">1000" -in m.subreads.bam | bamtools convert -format fasta -out m.subreads.filter.fasta
$ bamtools filter -length ">1000" -tag "rq:>0.85" -in m.subreads.bam | bamtools convert -format fasta -out m.subreads.filterRQ.fasta
```

## CCS bam to fasta/q
A CCS bam file can be converted to fasta/q using the same commands as for subreads, with the added ability to filter by number of subreads passes:
```
$ bamtools filter -length ">500" -tag "np:>5" -in m.ccs.bam | bamtools convert -format fastq -out m.ccs.fastq
```
For CCS reads the RQ value refers to the predicted accuracy of the CCS read. To generate a fastq for all reads between 1400 kb and 1600 kb at a predicted accuracy of 99.9%.
```
$ bamtools filter -length ">1400" -in m.ccs.bam | bamtools filter -length "<1600" -tag "rq:>0.999" | bamtools convert -format fastq -out m.ccs.filt.fastq
```