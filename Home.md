Welcome to the 2025 Nextflow workshop wiki!

## Agenda

[Recording]()

|**Time**|**Lecture**                |**Lab**                             |
|:-      |:-                         |:-                                  |
||[Workshop Overview](https://docs.google.com/presentation/d/1qxpa7Dy5uQGrlDkdpOVwtiNySWpIR64W5VPoaEpIyjY/edit?usp=share_link)|                                    |
||                           |[[Lab 01: Introduction to ISAAC‐NG]]|
||[Introduction to Nextflow](https://docs.google.com/presentation/d/1qxpa7Dy5uQGrlDkdpOVwtiNySWpIR64W5VPoaEpIyjY/edit?usp=share_link)|                                    |
||                           |[[Lab 02: Processes and Workflows]] |
||[Nextflow output](https://docs.google.com/presentation/d/12xe8ryGRB9QU_8WPBIHOEirxk5Bytq5VHxmM2EeXIbs/edit?usp=share_link)|                                    |
||                           |[[Lab 03: Parsing Nextflow Output]] |
||[Nextflow projects](https://docs.google.com/presentation/d/12xe8ryGRB9QU_8WPBIHOEirxk5Bytq5VHxmM2EeXIbs/edit?usp=share_link)|                             |
||                           |[[Lab 04: Structuring Projects and Inputs]]|
||10 minute break            | :coffee:                    |               |
||                           |[[Lab 06: Calling Containers with Nextflow]]|
||                           |[[Lab 07: Building Containers with Docker]]|
||                           |[[Lab 08: Putting it all together]]|


## Data used in this course:
We'll be using a practice RNA-Seq [dataset from the Griffith Lab](https://github.com/griffithlab/rnaseq_tutorial/wiki/RNAseq-Data). If you would like to practice on an alternative small dataset consisting of fastq files, you are welcome to do so.

To Download the data, in your personal UTK0262 NF_workshop directory, navigate to `raw_data/fastq_seqs`. Run the `get_fastq_seqs.sh` script to start downloading the raw fastq reads. Likewise, the `raw_data/refs` directory contains the script `get_refs.sh` to download the reference chromosome and annotation (gtf) file.

## Other useful resources:
Nextflow:
- [Nextflow recommended training materials](https://www.nextflow.io/blog/2023/learn-nextflow-in-2023.html)
- [Software Carpentries Nextflow Lessons](https://carpentries-incubator.github.io/workflows-nextflow/index.html) (in development)
- [Nextflow Slack Channel](https://nextflow.slack.com/join/shared_invite/zt-25g26iem9-AuQsk8mlPnYGKTY11koiog#/shared-invite/email)
- [NF-core](https://nf-co.re)

Containers:
- [Moreau et al 2023 Containers for computational reproducibility](https://www.nature.com/articles/s43586-023-00236-9)
- [BioContainers recipes](https://github.com/BioContainers/containers)


