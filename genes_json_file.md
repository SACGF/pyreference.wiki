PyReference now uses [cdot](https://github.com/SACGF/cdot) data files for loading gene/transcript information. [cdot](https://github.com/SACGF/cdot) provides transcripts for [HGVS](http://varnomen.hgvs.org/) resolution, and needs to work with all historical and latest versions of GTF/GFF3s from RefSeq and Ensembl. Making a JSON format that can work with both projects reduces effort going forward.

## Download prebuilt files

[cdot](https://github.com/SACGF/cdot) hosts pre-built JSON data.

Below are the latest files for Refseq/Ensembl. Note: GRCh37 is not updated frequently so can be quite old.

### RefSeq

* [RefSeq GRCh37](https://cdot.cc/download/refseq/GRCh37/GCF_000001405.25_GRCh37.p13_genomic.105.20220307.gff.json.gz) - annotation v105 (2022-03-07) 16Mb
* [RefSeq GRCh38](https://cdot.cc/download/refseq/GRCh38/GCF_000001405.40_GRCh38.p14_genomic.gff.json.gz) - annotation v110 (2022-04-12) 28Mb

### Ensembl

* [Ensembl 37 only](https://cdot.cc/download/ensembl/GRCh37/Homo_sapiens.GRCh37.87.gtf.json.gz) annotation v87 (2017-03-20) - 27Mb
* [Ensembl 38 only](https://cdot.cc/download/ensembl/GRCh38/Homo_sapiens.GRCh38.108.gtf.json.gz) annotation v108 (2022-10-04) - 34Mb

## Create from GFF/GTF

See [cdot wiki](https://github.com/SACGF/cdot/wiki)

```
git clone https://github.com/SACGF/cdot
export CDOT_DIR=$(pwd)/cdot/generate_transcript_data

# This generates a gene info JSON file (only need 1 for all generated gene JSON files)
export EMAIL=you@youremail.com  # Make sure to change this
${CDOT_DIR}/gene_info.sh
CDOT_VERSION=$(${CDOT_DIR}/cdot_json.py --version)
GENE_INFO_JSON=gene-info-${CDOT_VERSION}.json.gz

# Example for refseq GRCh38
FILENAME=GCF_000001405.40_GRCh38.p14_genomic.gff.gz
URL=https://ftp.ncbi.nlm.nih.gov/refseq/H_sapiens/annotation/annotation_releases/110/GCF_000001405.40_GRCh38.p14/${FILENAME}
wget ${URL}
cdot/generate_transcript_data/cdot_json.py gff3_to_json --url=${URL} --genome-build=GRCh38 --gene-info-json ${GENE_INFO_JSON} --output ${FILENAME}.json.gz ${FILENAME}
```
