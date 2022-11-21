### Indexed fasta files

For fast random access, we need [indexed fasta files](http://www.htslib.org/doc/samtools-faidx.html) which means they must be compressed with [BGZip](https://manpages.ubuntu.com/manpages/jammy/man1/bgzip.1.html)

If your files are gzipped, you will see the error:

```
[E::fai_build3_core] Cannot index files compressed with gzip, please use bgzip
```

### Download

Pick your fasta from [NCBI human genome assemblies](https://ftp.ncbi.nlm.nih.gov/genomes/refseq/vertebrate_mammalian/Homo_sapiens/all_assembly_versions/)

You can download and bgzip in 1 step via:

```
FASTA_VERSION=GCF_000001405.40_GRCh38.p14
FASTA_FILE=${FASTA_VERSION}_genomic.fna.gz
wget --quiet -O - https://ftp.ncbi.nlm.nih.gov/genomes/refseq/vertebrate_mammalian/Homo_sapiens/all_assembly_versions/${FASTA_VERSION}/${FASTA_FILE} | gzip -d | bgzip > ${FASTA_FILE}
samtools faidx ${FASTA_FILE}
```