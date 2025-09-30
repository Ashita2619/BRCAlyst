# BRCAlyst
RNA-Seq analysis pipeline for Breast Cancer data downloaded from NCBI SRA.

1. Fetch Breast cancer data from NCBI SRA filter/tailor according to your needs. Here i have used RNA paired end fastq data sequenced from Illumina.
2. Download SRAtoolKit in your local linux machine.
3. Use command prefetch SRR.....
4. fastq-dump --split-files /path/ (where .sra file is present)
5. Reference genome download
6. RnaSeq analysis step to be performed but i am using Nextflow and docker for faster analysis.
7. Machine Learning modeling by combining Meta data from Kaggle with your RNASeq output.

Draft will change it once everything its done.
