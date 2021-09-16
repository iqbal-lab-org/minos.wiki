This page describes running Minos on a single sample. The use-case
is that you have one or more VCF files (probably generated using different
methods), with calls with respect to the same reference genome.
These calls can overlap and/or be at the same positions, or be completely
different -- it does not matter and Minos will handle this by merging
all overlapping variants.
Minos will take all variants from all input VCF files, and genotype your
sample at each site. The output is a single VCF file.

# Input files

Required input files:
1. The reference genome in FASTA format (must be the same reference as used in all VCF files).
2. At least one VCF file of calls (with respect to the reference FASTA from 1)
3. At least one reads file, in FASTA/Q or BAM format.

# Command line

Run this command:

```
minos adjudicate --reads reads.fastq.gz outdir ref.fasta 1.vcf 2.vcf
```

Notes:
* the `--reads` option can be used as many times as you like - once for each reads file.
  Paired info is not used, so the order of these files does not matter, eg if you have paired
  reads in two files.
* `outdir` should  not exist, and is the output directory that will be made to store
  all output files (you can add the `--force` option to overwrite `outdir` if you're feeling
  confident)
* You can list as many VCF files as you like at the end of the command - in
  that example there are two files.


## Basic command line options

To be completed


# Output files

To be completed

# Advanced options

To be completed