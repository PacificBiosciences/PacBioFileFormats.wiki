IGV is a nice genome browser but it takes a little tweaking to get it to work well with long read data.  Here are some tips.

## Using IGV for checking assembly quality or confirming SV calls


If you use Falcon for genome assembly, and you like to check how consistent the reads and the contigs are, I use IGV for visualization.  There are two levels.  You can align the error corrected reads to the references or the raw sequences to the references.  I typically use blasr to align the raw sequences and "bwa mem" for error corrected sequences.  

Unlike other short read technologies, you will need to increase the size of the window to see the larger range. You can go to Menu->View->Alignment to change "Visibility range threshold" to see details in larger genomic window. The caveat is the IGV might use too much memory espcially it does keep all CIGAR information. It is a good idea to increase the memory that IGV can allocate when you start IGV. (See IGV's website for that.)  

JC
