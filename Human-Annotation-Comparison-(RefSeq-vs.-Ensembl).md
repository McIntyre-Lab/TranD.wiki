# **Table of Contents**
- [Convert chromosome IDs](#convert-chromosome-ids)
    - [Clone and install cthreepo](#clone-and-install-cthreepo)
    - [Download input files](#download-input-files)
    - [Convert chromosome IDs with cthreepo](#convert-chromosome-ids-with-cthreepo)
- [Get common associated gene_id values](#get-common-associated-gene_id-values)
    - [Run gffcompare on refseq GTF using ensembl GTF file for annotation](#run-gffcompare-on-refseq-gtf-using-ensembl-gtf-file-for-annotation)
- [Create Transcript Model Map](#create-transcript-model-map)
    - [Note on Generating TranD Output](#note-on-generating-trand-output)

Below is a description of the method used to compare the Human hg38 RefSeq and Ensembl annotations using TranD and generate a [transcript model map](https://github.com/McIntyre-Lab/TranD/wiki/Create-within-Species-Transcript-Model-Map).

***

All steps are described below and more detailed [documentation](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/human_hg38_refseq_vs_ensembl/documentation/) and [scripts](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/human_hg38_refseq_vs_ensembl/scripts/) in the links provided.

For more information on how to run TranD, see the [User Guide](https://github.com/McIntyre-Lab/TranD/wiki/User-Guide).

# Convert chromosome IDs
Convert chromosome ID of RefSeq (formated NC_###.#) to Ensembl chromsome ID (formated 1, 2, 3, etc.) using [cthreepo](https://github.com/vkkodali/cthreepo).

### Clone and install [cthreepo](https://github.com/vkkodali/cthreepo)
```
$ git clone https://github.com/vkkodali/cthreepo.git
$ conda create -n cthreepo python=3.7
$ conda activate cthreepo
$ cd cthreepo
$ python setup.py install
```

### Download input files
* RefSeq Input [GTF](https://ftp.ncbi.nlm.nih.gov/genomes/refseq/vertebrate_mammalian/Homo_sapiens/annotation_releases/109.20210514/GCF_000001405.39_GRCh38.p13/GCF_000001405.39_GRCh38.p13_genomic.gtf.gz) [Assembly Report](https://ftp.ncbi.nlm.nih.gov/genomes/refseq/vertebrate_mammalian/Homo_sapiens/annotation_releases/109.20210514/GCF_000001405.39_GRCh38.p13/GCF_000001405.39_GRCh38.p13_assembly_report.txt)
* Ensembl Input [GTF](http://ftp.ensembl.org/pub/release-104/gtf/homo_sapiens/Homo_sapiens.GRCh38.104.chr_patch_hapl_scaff.gtf.gz)

### Convert chromosome IDs with [cthreepo](https://github.com/vkkodali/cthreepo)
For RefSeq to Ensembl chromosome IDs:
```
cthreepo \
--infile <(zcat < GCF_000001405.39_GRCh38.p13_genomic.gtf.gz) \
--id_from rs \
--id_to ens \
--format gtf \
--mapfile GCF_000001405.39_GRCh38.p13_assembly_report.txt \
--outfile refseq_GCF_000001405.39_GRCh38.p13_genomic_converted_ens.gtf
```
For Ensembl scaffolds to be consistent with the converted RefSeq chromosome IDs:
```
cthreepo \
--infile <(zcat < Homo_sapiens.GRCh38.104.chr_patch_hapl_scaff.gtf.gz) \
--id_from ens \
--id_to ens \
--format gtf \
--mapfile GCF_000001405.39_GRCh38.p13_assembly_report.txt \
--outfile ensembl_Homo_sapiens.GRCh38.104.chr_patch_hapl_scaff_converted_ens.gtf
```

# Get common associated gene_id values
To compare splice junction chains across transcripts with TranD, genes with overlapping exons (on the same strand) are given a common gene_id
by using [GFFcompare](http://ccb.jhu.edu/software/stringtie/gffcompare.shtml) to find overlapping exons (For simplicity, scaffolds were removed):
```
awk '$3=="transcript"||$3=="exon"' refseq_GCF_000001405.39_GRCh38.p13_genomic_converted_ens.gtf | \
    awk -v chr='1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,X,Y,MT' \
    'index(","chr",",","$1",")' \
    > /path/to/temp/refseq_intmd.gtf

awk '$3=="transcript"||$3=="exon"' ensembl_Homo_sapiens.GRCh38.104.chr_patch_hapl_scaff_converted_ens.gtf | \
    awk -v chr='1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,X,Y,MT' \
    'index(","chr",",","$1",")' \
    > /path/to/output/hg38_ensembl_xrpt_exon.gtf
```

## Run gffcompare on refseq GTF using ensembl GTF file for annotation
```
./gffcompare \
    -r /path/to/output/hg38_ensembl_xrpt_exon.gtf \ # File to map transcripts to
    -o /path/to/output/hg38_refseq_2_ensembl \      # Output Prefix
    /path/to/temp/refseq_intmd.gtf                  # Input File
```
To update the GTF files with the corrected associated gene_id values, use the TranD utility [correct_gffcompare_GTF_gene_id.py](https://github.com/McIntyre-Lab/TranD/utilities/correct_gffcompare_GTF_gene_id.py):
```
python correct_gffcompare_GTF_gene_id.py \
    -a ${OUTD}/hg38_refseq_2_ensembl.annotated.gtf \
    -k \
    -g ${ROZ}/${RSGTF} \
    -o ${OUTD}/hg38_refseq_2_ensembl_corrected_associated_gene.gtf
```
NOTE: The -k argument used here ensures that if there is a RefSeq gene with no exon overlap to an Ensembl gene, the RefSeq gene retains the RefSeq gene_id value (without the -k option, all gene_id values are replaced with either a reference gene_id or a gffcompare XLOC identifier)

# Create Transcript Model Map
From here, further analysis can be done by following the steps of creating a [Transcript Model Map](https://github.com/McIntyre-Lab/TranD/wiki/Create-within-Species-Transcript-Model-Map) using the corrected Ensembl (hg38_ensembl_xrpt_exon.gtf) and RefSeq (hg38_refseq_2_ensembl_corrected_associated_gene.gtf) GTFs as GTF1 and GTF2.

An example [Transcript Model]() Map for human data (with the two original input GTFs) can be found at the link provided.

### Note on Generating TranD Output:

Due to the significant size of human data, using TranD on the full GTF files may a long time to run. To reduce the time to run the GTF files can be split by chromosome and run separately as array jobs on a cluster, as shown here (NOTE: looping over the chromosomes on a single machine will not decrease runtime):

```
## Subset input GTF files for chromosome
awk -v chrom=${CHROM} '$1==chrom' \
    ${OUTD}/TranD_consol_gene_hg38_refseq_2_ensembl/consolidated_transcriptome.gtf \
    > ${ROZ}/hg38_refseq_2_ensembl.gtf
awk -v chrom=${CHROM} '$1==chrom' \
    ${OUTD}/TranD_consol_gene_hg38_ensembl/consolidated_transcriptome.gtf \
    > ${ROZ}/hg38_ensembl.gtf

    trand \
        ${ROZ}/hg38_refseq_2_ensembl.gtf \
        ${ROZ}/hg38_ensembl.gtf \
        -e pairwise \
        -1 hg38_refseq_2_ensembl \
        -2 hg38_ensembl \
        -p all \
        -l ${OUTD}/chrom_${CHROM}/TranD_consol_hg38_refseq_2_ensembl_vs_ensembl_${CHROM}.log \
        -d \
        -o ${OUTD}/chrom_${CHROM} \
        -n $SLURM_CPUS_ON_NODE \
        -f
```

Once all chromosomes of interest have completed TranD 2 GTF, the outputs can be combined and all data replotted to get the summarizing TranD figures across all chromosomes using the TranD plotting utility [plot_trand_from_output_files.py](https://github.com/McIntyre-Lab/TranD/utilities/plot_trand_from_output_files.py):
```
## Concatenate all pairwise transcript distance output
awk 'FNR==1 && NR!=1{next;}{print}' \
    ${OUTD}/chrom_*/*_pairwise_transcript_distance.csv \
    > ${OUTD}/all_chrom_pairwise_transcript_distance.csv

## Concatenate all gtf1_only.gtf and gtf2_only.gtf files
cat ${OUTD}/chrom_*/*_gtf1_only.gtf \
    > ${OUTD}/all_chrom_gtf1_only.gtf
cat ${OUTD}/chrom_*/*_gtf2_only.gtf \
    > ${OUTD}/all_chrom_gtf2_only.gtf

## Plot
python plot_trand_from_output_files.py \
    -p2 ${OUTD}/all_chrom_pairwise_transcript_distance.csv \
    -n1 hg38_refseq_2_ensembl \
    -n2 hg38_ensembl \
    -g1 ${OUTD}/all_chrom_gtf1_only.gtf \
    -g2 ${OUTD}/all_chrom_gtf2_only.gtf \
    -f \
    -o ${OUTD}
```

TranD 2 GTF output for RefSeq vs. Ensembl can be found [here](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/human_hg38_refseq_vs_ensembl/).

[union reference](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/human_hg38_refseq_vs_ensembl/union_reference/consolidated_transcriptome.gtf)

An example union reference can be downloaded [here](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/human_hg38_refseq_vs_ensembl/union_reference/consolidated_transcriptome.gtf). (Note for me: This is an old file created using consolidation).