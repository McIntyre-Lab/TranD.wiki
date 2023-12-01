# **Table of Contents**
- [Introduction](#introduction)
    - [Input Files](#input-files)
- [Prepare Orthologous Gene File](#prepare-orthologous-gene-file)
- [Get reference transcript FASTA sequences](#get-reference-transcript-fasta-sequences)
- [Map reference transcript sequences](#map-reference-transcript-sequences)
- [Convert SAM alignment files to GTF annotation files](#convert-sam-alignment-files-to-gtf-annotation-files)
- [Get common associated gene_id values](#get-common-associated-gene_id-values)
- [Optional: Compare mapped transcripts to reference annotation](#optional-compare-mapped-transcripts-to-reference-annotation)
- [Transcript Model Map](#transcript-model-map)
- [Make Cross-Species Comparison File](#make-cross-species-comparison-file)
- [Example Output](#example-output)


# Introduction
Below is a description of the method used to compare the _Drosophila_ species reference annotations of _D. melanogaster_ FlyBase r6.17 and _D. simulans_ FlyBase r2.02 and generate a transcript model map (TMM) on both _D. melanogaster_ and _D. simulans_ coordinates. We have also generated a cross-species transcript comparison file, comparing both transcript model maps to truly compare both species' transcriptomes. The final output (both TMMs and this comparison file) are linked [below](#example-output).

For more information on how to run and install TranD, see the [User Guide](https://github.com/McIntyre-Lab/TranD/wiki/User-Guide).

All steps described below are also implemented as 2 Nextflow scripts: 

### Input Files
- _D. melanogaster_ FlyBase reference annotation (r6.17) (aka, "mel"): [GTF](https://ftp.flybase.net/releases/FB2017_04/dmel_r6.17/gtf/dmel-all-r6.17.gtf.gz)
- _D. simulans_ reference annotation (r2.02) (aka, "sim"): [GTF](https://ftp.flybase.net/releases/FB2017_04/dsim_r2.02/gtf/dsim-all-r2.02.gtf.gz)
- [Annotated ortholog file from FlyBase](https://ftp.flybase.net/releases/FB2017_04/precomputed_files/orthologs/dmel_orthologs_in_drosophila_species_fb_2017_04.tsv.gz)
    - From the FB2017_04 Release of FlyBase

All steps are described below and in more detailed [documentation](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/documentation/) and [scripts](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/scripts/).
***

# Prepare orthologous gene file
The following steps will result in the creation of four GTF files (2 species mapped onto each genome), which can then be used in the Transcript Model Map pipeline.

First, reformat [annotated ortholog file from FlyBase](https://ftp.flybase.net/releases/FB2017_04/precomputed_files/orthologs/dmel_orthologs_in_drosophila_species_fb_2017_04.tsv.gz) to contain only _D. melanogaster_ to _D. simulans_ using the python script [reformat_FB_orthologs.py](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/scripts/reformat_FB_orthologs.py). Split coordinates into separate columns (FlyBase format = start..end), make strand value +/- (FlyBase format = 1/-1), remove “Dsim\” from the Ortholog_GeneSymbol elements, and flag one-to-one orthologs (one D. simulans gene is orthologous to only one D. melanogaster gene and vice versa).

```
python reformat_FB_orthologs.py \
    -i dmel_orthologs_in_drosophila_species_fb_2017_04.tsv \ # Input File
    -s Dsim \    # Species to select (sim)
    -n sim \     # Name of the species
    -o dmel_orthologs_dsim_fb_2017_04.csv # Output location
```

# Get reference transcript FASTA sequences
Extract transcript sequences to be mapped to the reference genome of each species.

First, the single trans-spliced gene in D. melanogaster (mod(mdf4) - FBgn0002781) is first removed from the reference GTF annotation file using the TranD utility [subset_gtf.py](https://github.com/McIntyre-Lab/TranD/blob/main/utilities/subset_gtf.py):

```
cat "FBgn0002781" > exclude_gene.txt

python subset_gtf.py \
    -g dmel-all-r6.17.gtf \
    -t gene_id \
    -e exclude_gene.txt \
    -o dmel-all-r6.17_mod.gtf
```

Using [gffread](http://ccb.jhu.edu/software/stringtie/gff.shtml#gffread) transcript sequences are extracted using the reference annotation and genome sequences:

```
gffread --w-nocds -w dmel-all-r6.17_xcrpt_seq.fasta -g dmel-all-chromosome-r6.17.fasta dmel-all-r6.17_mod.gtf

gffread --w-nocds -w dsim-all-r2.02_xcrpt_seq.fasta -g dsim-all-chromosome-r2.02.fasta dsim-all-r2.02.gtf
```
This step is also described in this [NextFlow Script](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/scripts/NF_get_ref_transcript_fasta.nf).

# Map reference transcript sequences

All of the following steps leading to the creation of the corrected GTF file are also described in this [NextFlow Script](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/scripts/NF_compare_species_ref_04ksb.nf).

Using [minimap2](https://github.com/lh3/minimap2) map the reference transcript sequences to both genome coordinates (mel2mel, mel2sim, sim2mel, sim2sim).

Mapping back to the associated reference genome will aid in identifying genes/transcripts that may be affected by the mapping algorithm and cannot be accurately compared across the species.

```
minimap2 --secondary=no -u f -ax splice -C 5 dmel-all-chromosome-r6.17.fasta dmel-all-r6.17_xcrpt_seq.fasta > mel2mel_minimap2.sam

minimap2 --secondary=no -u f -ax splice -C 5 dsim-all-chromosome-r2.02.fasta dmel-all-r6.17_xcrpt_seq.fasta > mel2sim_minimap2.sam

minimap2 --secondary=no -u f -ax splice -C 5 dmel-all-chromosome-r6.17.fasta dsim-all-r2.02_xcrpt_seq.fasta > sim2mel_minimap2.sam

minimap2 --secondary=no -u f -ax splice -C 5 dsim-all-chromosome-r2.02.fasta dsim-all-r2.02_xcrpt_seq.fasta > sim2sim_minimap2.sam
```


# Convert SAM alignment files to GTF annotation files
SAM files are converted to BAM files with [samtools view](https://www.htslib.org/doc/samtools-view.html)

```
samtools view -b -F 2048 mel2mel_minimap2.sam > mel2mel_minimap2.bam

samtools view -b -F 2048 mel2sim_minimap2.sam > mel2sim_minimap2.bam

samtools view -b -F 2048 sim2mel_minimap2.sam > sim2mel_minimap2.bam

samtools view -b -F 2048 sim2sim_minimap2.sam > sim2sim_minimap2.bam
```

BAM files are converted to BED12 files with [bedtools bamtobed](https://bedtools.readthedocs.io/en/latest/content/tools/bamtobed.html)

```
bedtools bamtobed -split -i mel2mel_minimap2.bam > mel2mel_minimap2.bed

bedtools bamtobed -split -i mel2sim_minimap2.bam > mel2sim_minimap2.bed

bedtools bamtobed -split -i sim2mel_minimap2.bam > sim2mel_minimap2.bed

bedtools bamtobed -split -i sim2sim_minimap2.bam > sim2sim_minimap2.bed
```

BED12 files are converted to GTF files using information from the BED12:

```
awk -v name=mel2mel -F "\t" '{{print $1"\t"name"\t""exon""\t"$2+1"\t"$3"\t"".""\t"$6"\t"".""\t""gene_id " "\\"" $4 "\\"" "; " "transcript_id " "\\"" $4 "\\"" ";"}}' mel2mel_minimap2.bed > mel2mel_minimap2.gtf

awk -v name=mel2sim -F "\t" '{{print $1"\t"name"\t""exon""\t"$2+1"\t"$3"\t"".""\t"$6"\t"".""\t""gene_id " "\\"" $4 "\\"" "; " "transcript_id " "\\"" $4 "\\"" ";"}}' mel2sim_minimap2.bed > mel2sim_minimap2.gtf

awk -v name=sim2mel -F "\t" '{{print $1"\t"name"\t""exon""\t"$2+1"\t"$3"\t"".""\t"$6"\t"".""\t""gene_id " "\\"" $4 "\\"" "; " "transcript_id " "\\"" $4 "\\"" ";"}}' sim2mel_minimap2.bed > sim2mel_minimap2.gtf

awk -v name=sim2sim -F "\t" '{{print $1"\t"name"\t""exon""\t"$2+1"\t"$3"\t"".""\t"$6"\t"".""\t""gene_id " "\\"" $4 "\\"" "; " "transcript_id " "\\"" $4 "\\"" ";"}}' sim2sim_minimap2.bed > sim2sim_minimap2.gtf
```

# Get common associated gene_id values

To compare splice junction chains across transcripts with TranD, genes with overlapping exons (on the same strand) are given a common gene_id [GFFcompare](http://ccb.jhu.edu/software/stringtie/gffcompare.shtml) is used to find overlapping exons:

```
gffcompare -r dmel-all-r6.17.gtf -o mel2mel mel2mel_minimap2.gtf

gffcompare -r dsim-all-r2.02.gtf -o mel2sim mel2sim_minimap2.gtf

gffcompare -r dmel-all-r6.17.gtf -o sim2mel sim2mel_minimap2.gtf

gffcompare -r dsim-all-r2.02.gtf -o sim2sim sim2sim_minimap2.gtf
```

To update the GTF files with the corrected associated gene_id values, use the TranD utility [correct_gffcompare_GTF_gene_id.py](https://github.com/McIntyre-Lab/TranD/utilities/correct_gffcompare_GTF_gene_id.py):
```
python correct_gffcompare_GTF_gene_id.py \
    -a mel2mel.annotated.gtf \
    -g mel2mel_minimap2.gtf \
    -o mel2mel_corrected_associated_gene.gtf

python correct_gffcompare_GTF_gene_id.py \
    -a mel2sim.annotated.gtf \
    -g mel2sim_minimap2.gtf \
    -o mel2sim_corrected_associated_gene.gtf

python correct_gffcompare_GTF_gene_id.py \
    -a sim2mel.annotated.gtf \
    -g sim2mel_minimap2.gtf \
    -o sim2mel_corrected_associated_gene.gtf

python correct_gffcompare_GTF_gene_id.py \
    -a sim2sim.annotated.gtf \
    -g sim2sim_minimap2.gtf \
    -o sim2sim_corrected_associated_gene.gtf
```
NOTE: All gene_id values are given either a reference gene_id (if there is an exon overlap on the same strand) or a gffcompare XLOC identifier (if there is no exon overlap with a reference gene).

The resulting 4 GTFs from this step will be the files entered into the Transcript Model Map pipeline with mel2mel/sim2mel as one pair, and mel2sim/sim2sim as the other. For reference, these GTFs can be downloaded here:

* [mel2mel_corrected_associated_gene.gtf](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/documentation/process_files/mel2mel_corrected_associated_gene.gtf)
* [sim2mel_corrected_associated_gene.gtf](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/documentation/process_files/sim2mel_corrected_associated_gene.gtf)
* [mel2sim_corrected_associated_gene.gtf](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/documentation/process_files/mel2sim_corrected_associated_gene.gtf)
* [sim2sim_corrected_associated_gene.gtf](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/documentation/process_files/sim2sim_corrected_associated_gene.gtf)

**If this full mapping process is not done, it can cause errors when running TranD. See more [here](https://github.com/McIntyre-Lab/TranD/wiki/User-Guide#important-disclaimerscommon-errors).**

# (Optional) Compare mapped transcripts to reference annotation

Compare the coordinates of mapped transcripts to the associated reference annotation within each species to identify any differences in annotation caused by mapping of the transcripts.

The below example is for the D. melanogaster transcripts mapped to the D. melanogaster genome. The same process will also be done for the D. simulans transcripts mapped to the D. simulans genome.

```
TD_OUT=TranD_mel2mel_map_check
    mkdir -p ${TD_OUT}

Add prefix of "map" to mapped GTF transcript_id values.
python add_prefix_gtf.py \
    -g mel2mel_corrected_associated_gene.gtf \
    -t transcript_id \
    -p map \
    -o ${TD_OUT}/mel2mel_map_prefix.gtf

cat dmel-all-r6.17.gtf ${TD_OUT}/mel2mel_map_prefix.gtf \
    > ${TD_OUT}/mel2mel_map_check.gtf

python id_ujc.py \
    --gtf mel2mel_ref_map.gtf \
    --transcript-prefix mel \
    --skip-gtf \
    -o ${TD_OUT} \
    -p mel2mel_ref
```

The above process combines mapped reference genes and annotated orthologous gene information. id_ujc.py identifies genes that do not reciprocally map back to the annotation in either species for (optional) remove from further comparisons. This can be done by checking the CSV key file produced by the utility and assuring each mapped transcript is in the same UJC as the annotated transcript.

NOTE: In the D. melanogaster vs. D. simulans comparison, we have retained all transcripts, but noted where there are differences in the mapping location compared to the respective annotation GTF.

The --gene2 and --gene2 arguments are the names used in the ortholog file for gene_id values.

```
python make_mapped_ref_ortho_gene_list_03avn.py \
    --species1 /TranD_mel2mel_map_check/mel2mel_ref_ujc_id.csv \
    --species2 /TranD_sim2sim_map_check/sim2sim_ref_ujc_id.csv \
    -n1 mel \
    -n2 sim \
    --ortholog dmel_orthologs_dsim_fb_2017_04.csv \
    --gene1 mel_geneID \
    --gene2 sim_geneID \
    -o mel_sim_mapped_ortho_gene_info.csv \
    -list1 mel_mapped_retained_gene.txt \
    -list2 sim_mapped_retained_gene.txt \
    > mel_sim_ortho_map_counts.txt
```

Subset mapped GTF for transcripts that map back properly (OPTIONAL):

Subset GTF using the TranD utility [subset_gtf.py](https://github.com/McIntyre-Lab/TranD/blob/main/utilities/subset_gtf.py) for genes that "pass" in mapping and comparison to the annotation. Passing genes have all transcripts map back to the same reference junctions (FSM).

```
# Make sure to replace "SUBSET_GENE" with the list of genes that "pass"
for NAME in mel sim; do
    python subset_gtf.py \
        -g !{OUTD}/${NAME}2${REF}_corrected_associated_gene.gtf \
        -t gene_id \
        -i !{SUBSET_GENE} \
        -o !{OUTD}/${NAME}2${REF}_subset_mapped_ref.gtf
done
```

# Transcript Model Map
From here, further analysis can be done by following the [Transcript Model Map](https://github.com/McIntyre-Lab/TranD/wiki/Create-within-Species-Transcript-Model-Map) pipeline once for each genome to create the Union Reference, Pair Classification File, and Union ERG Files for each genome. Meaning, use mel2mel and sim2mel as GTF1 and GTF2 and create a TMM, then use mel2sim and sim2sim as GTF1 and GTF2 and create a TMM.

**For a general idea on how long it would take to run TranD 2 GTF for an analysis like this, please see the [Pre-Computed Files](https://github.com/McIntyre-Lab/TranD/wiki/Precomputed-Files#trand-runtime-chart).**

The TMMs created for mel and sim can be found in the [Example Output](#example-output) linked below.

TMMs created for each species can be compared by comparing each portion of the TMM, along with the creation of the cross-species comparison file:

# Make Cross-Species Comparison File
The Cross-Species Comparison File (or cross-species union map) contains information on the comparison between two transcripts across two separate genomes. It is the result of merging the pair classification file with the list of ERG_ids in the *_xscript_output.csv from the Union ERG files (for ease of reference, we can call this the speciesRef_pair information file). This file can be used to compare two TMMs by merging the two speciesRef_pair files based on `transcript_1` (transcripts from species one, mel) and `transcript_2` (transcripts from species one, sim). SAS code for this process can be found in the [scripts](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/scripts/), with a python script in progress.

An example cross-species comparison file and both "speciesRef_pair" files are linked below in [Example Output](#example-output) for reference.

# Example Output
- MEL TMM: [Link](https://data.rc.ufl.edu/pub/mcintyre/trand/tmm/mel_tmm/) 
- SIM TMM: [Link](https://data.rc.ufl.edu/pub/mcintyre/trand/tmm/sim_tmm/)
- Cross-Species Comparison File: [Link](https://data.rc.ufl.edu/pub/mcintyre/trand/tmm/cross_dros_species/)


