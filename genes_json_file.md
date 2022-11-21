PyReference now uses [cdot](https://github.com/SACGF/cdot) data files for loading gene/transcript information. [cdot](https://github.com/SACGF/cdot) provides transcripts for [HGVS](http://varnomen.hgvs.org/) resolution, and needs to work with all historical and latest versions of GTF/GFF3s from RefSeq and Ensembl. Making a JSON format that can work with both projects reduces effort going forward.


* [Download prebuilt GRCh37/GRCh38 RefSeq/Ensembl files](download_genes_json_files)
* [Creating Genes JSON files](creating_genes_json_files)