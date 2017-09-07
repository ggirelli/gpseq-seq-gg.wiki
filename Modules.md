1. Quality Control
---

The Quality Control (QC) module runs `fastqc` on the input `fastq` files. A quality report (in `html` format) is generated in the `aux` output subfolder. More details on how to interpret the report is available [here](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/).

2. File Generation
---

The file generation module uncompresses the input `fastq` files and generate both fastq and fasta files both with normal format and with one fragment per line.

3. Pattern Filter
---

The pattern filtering module runs `scan_for_matches` to identify those reads in the library that contain the pattern specified in the `patterns.tsv` file.

Following `scan_for_matches` syntax, it is fairly simple to specify portions of the fragment of un/known length and sequence, allowing also for mismatches, insertion and/or deletions if needed. More details on the syntax, with examples, are available [here](http://iubio.bio.indiana.edu/soft/molbio/pattern/scan_for_matches.readme).

