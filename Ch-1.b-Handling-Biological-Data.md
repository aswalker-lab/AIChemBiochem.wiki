In this chapter we will discuss how to handle biological sequence data in Biopython. 
# File types for sequence data
Biological sequence data are primarily stored as fasta or genbank files. Fasta files consist of header lines that start with ">" and have information about the sequence (e.g. information like gene name or id, source organism, etc.) and sequence lines. Sequence can be on a single line or broken up into multiple lines. Fasta files can contain any type of sequence protein, RNA, or DNA. Example fasta formatting:

<br/>
Genbank files include DNA sequences and annotations, such as genes and coding sequences (CDS), and sometimes protein domain annotations. These additional protein annotations can also sometimes contain the protein sequence. Example genbank formatting:

<br/>
Biopython provides methods for reading and writing both fasta and genbank files, as well as for translating DNA to protein sequences.