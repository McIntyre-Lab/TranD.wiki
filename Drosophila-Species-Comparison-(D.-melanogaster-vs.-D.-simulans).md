Below is a description of the method used to compare the Drosophila species reference annotations of D. melanogaster FlyBase r6.17 and D. simulans FlyBase r2.02 and generate a union reference on [D. melanogaster genome coordinates](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/union_reference/union2mel_consolidated_transcriptome.gtf) and on [D. simulans genome coordinates](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/union_reference/union2mel_consolidated_transcriptome.gtf).

We have also generated a reciprocal minimum transcript comparison file found [here](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/dmel617_dsim202_transcript_ortholog_file.csv) that classifies transcript pairs as putative transcript orthologs (TO), exon region overlaps (ERO), reciprocal minimum pairs (RMP), or no reciprocal minimum (NRM) in the other species. [See below](#definitions-of-transcript-pair-classifications) for definitions of each classification.


All steps described below are implemented as 2 Nextflow scripts: [NF_get_ref_transcript_fasta.nf](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/scripts/NF_get_ref_transcript_fasta.nf) [NF_compare_species_ref.nf](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/scripts/NF_compare_species_ref.nf)

More detailed [documentation](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/documentation/) and [scripts](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/scripts/) are in the links provided.

For more information on how to run TranD, see the [User Guide](https://github.com/McIntyre-Lab/TranD/wiki/User-Guide).

# Prepare orthologous gene file

Reformat [annotated ortholog file from FlyBase](https://ftp.flybase.net/releases/FB2017_04/precomputed_files/orthologs/dmel_orthologs_in_drosophila_species_fb_2017_04.tsv.gz) to contain only D. melanogaster to D. simulans, split coordinates into separate columns (FlyBase format = start..end), make strand value +/- (FlyBase format = 1/-1), remove “Dsim\” from the Ortholog_GeneSymbol elements, and flag one-to-one orthologs (one D. simulans gene is orthologous to only one D. melanogaster gene and vice versa).

```
python reformat_FB_orthologs.py \
    -i dmel_orthologs_in_drosophila_species_fb_2017_04.tsv \
    -s Dsim \
    -n sim \
    -o dmel_orthologs_dsim_fb_2017_04.csv
```

# Get reference transcript FASTA sequences

Transcript sequences are extracted to be mapped to the reference genome of each species.

The single trans-spliced gene in D. melanogaster (mod(mdf4) - FBgn0002781) is first removed from the reference GTF annotation file using the TranD utility [subset_gtf_simple_03avn.py](https://github.com/McIntyre-Lab/TranD/blob/main/utilities/subset_gtf_simple_03avn.py):

```
cat "FBgn0002781" > exclude_gene.txt

python subset_gtf_simple_03avn.py \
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
These files 

# Map reference transcript sequences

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

To update the GTF files with the corrected associated gene_id values, use the TranD utility [correct_gffcompare_GTF_gene_id_05avn.py](https://github.com/McIntyre-Lab/TranD/utilities/correct_gffcompare_GTF_gene_id_05avn.py):
```
python correct_gffcompare_GTF_gene_id_05avn.py \
    -a mel2mel.annotated.gtf \
    -g mel2mel_minimap2.gtf \
    -o mel2mel_corrected_associated_gene.gtf

python correct_gffcompare_GTF_gene_id_05avn.py \
    -a mel2sim.annotated.gtf \
    -g mel2sim_minimap2.gtf \
    -o mel2sim_corrected_associated_gene.gtf

python correct_gffcompare_GTF_gene_id_05avn.py \
    -a sim2mel.annotated.gtf \
    -g sim2mel_minimap2.gtf \
    -o sim2mel_corrected_associated_gene.gtf

python correct_gffcompare_GTF_gene_id_05avn.py \
    -a sim2sim.annotated.gtf \
    -g sim2sim_minimap2.gtf \
    -o sim2sim_corrected_associated_gene.gtf
```
NOTE: All gene_id values are given either a reference gene_id (if there is an exon overlap on the same strand) or a gffcompare XLOC identifier (if there is no exon overlap with a reference gene).

# Compare mapped transcripts to reference annotation

Using TranD 2 GTF, compare the coordinates of mapped transcripts to the associated reference annotation within each species to identify any differences in annotation caused by mapping of the transcripts.

```
TD_OUT=TranD_mel2mel_ref_vs_map
    mkdir -p ${TD_OUT}

trand \
    ${REF_GTF} \
    ${CORRECTED_GTF} \
    -o ${TD_OUT} \
    -l ${TD_OUT}/TranD_mel2mel_annot_vs_map.log \
    -1 mel_ref \
    -2 mel_map \
    -p all \
    -f \
    -n ${N_CPU}


TD_OUT=TranD_sim2sim_ref_vs_map
    mkdir -p ${TD_OUT}

trand \
    ${REF_GTF} \
    ${CORRECTED_GTF} \
    -o ${TD_OUT} \
    -l ${TD_OUT}/TranD_sim2sim_annot_vs_map.log \
    -1 sim_ref \
    -2 sim_map \
    -p all \
    -f \
    -n ${N_CPU}
```

# Union reference

To make a union reference containing all unique splice junction chains across the two species, the mapped GTF of species each are concatenated together and consolidated with TranD on D. melanogaster coordinates and on D. simulans coordinates:

```
cat mel2mel_corrected_associated_gene.gtf sim2mel_corrected_associated_gene.gtf \
    > combine2mel_corrected_associated_gene.gtf
mkdir -p TranD_consol_union_2_mel

trand \
    combine2mel_corrected_associated_gene.gtf \
    -c \
    -k \
    -e gene \
    --consolidate \
    --consolPrefix tr \
    -x union2mel \
    -l TranD_consol_union_2_mel/TranD_consol_union_2_mel.log \
    -o TranD_consol_union_2_mel \
    -f \
    -n ${N_CPU}

cat mel2sim_corrected_associated_gene.gtf sim2sim_corrected_associated_gene.gtf \
    > combine2sim_corrected_associated_gene.gtf
mkdir -p TranD_consol_union_2_sim

trand \
    combine2sim_corrected_associated_gene.gtf \
    -c \
    -k \
    -e gene \
    --consolidate \
    --consolPrefix tr \
    -x union2sim \
    -l TranD_consol_union_2_sim/TranD_consol_union_2_sim.log \
    -o TranD_consol_union_2_sim \
    -f \
    -n ${N_CPU}
```

The GTF of the union reference on the D. melanogaster coordinates is TranD_consol_union_2_mel/union2mel_consolidated_transcriptome.gtf in the example given and can be downloaded from [here](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/union_reference/union2mel_consolidated_transcriptome.gtf).

The GTF of the union reference on the D. simulans coordinates is TranD_consol_union_2_sim/union2sim_consolidated_transcriptome.gtf in the example given and can be downloaded from [here](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/union_reference/union2sim_consolidated_transcriptome.gtf).


# Make D. melanogaster-D. simulans Reciprocal Minimum Transcript File

Add prefix of "map" to mapped GTF transcript_id values.
```
python $PROJ/scripts/add_prefix_gtf.py \
    -g mel2mel_corrected_associated_gene.gtf \
    -t transcript_id \
    -p map \
    -o TranD_mel2mel_consol_ref_map/mel2mel_map_prefix.gtf

python $PROJ/scripts/add_prefix_gtf.py \
    -g sim2sim_corrected_associated_gene.gtf \
    -t transcript_id \
    -p map \
    -o TranD_sim2sim_consol_ref_map/sim2sim_map_prefix.gtf
```

Concatenate mapped GTF and annotated reference GTF files.
```
cat dmel-all-r6.17.gtf TranD_mel2mel_consol_ref_map/mel2mel_map_prefix.gtf \
    > TranD_mel2mel_consol_ref_map/mel2mel_ref_map.gtf

cat dsim-all-r2.02.gtf TranD_sim2sim_consol_ref_map/sim2sim_map_prefix.gtf \
    > TranD_sim2sim_consol_ref_map/sim2sim_ref_map.gtf
```

Consolidate using TranD to identify transcripts that share splice junction chains
```
trand \
    TranD_mel2mel_consol_ref_map/mel2mel_ref_map.gtf \
    -c \
    --consolidate \
    --consolPrefix mel \
    -o TranD_mel2mel_consol_ref_map \
    -l TranD_mel2mel_consol_ref_map/TranD_mel2mel_consol_annot_map.log \
    -x mel_ref_map \
    -f \
    -n ${N_CPU}
```

Combine mapped reference genes and annotated orthologous gene information to identify genes that do not reciprocally map back to the annotation in either species.

```
python make_mapped_ref_ortho_gene_list_03avn.py \
    --pairwise1 TranD_mel2mel_ref_vs_map/mel_ref_vs_mel_map_pairwise_transcript_distance.csv \
    --pairwise2 TranD_sim2sim_ref_vs_map/sim_ref_vs_sim_map_pairwise_transcript_distance.csv \
    -n1 mel,mel_ref,mel_map \
    -n2 sim,sim_ref,sim_map \
    --ortholog dmel_orthologs_dsim_fb_2017_04.csv \
    --gene1 mel_geneID \
    --gene2 sim_geneID \
    -o mel_sim_mapped_ortho_gene_info.csv \
    -list1 mel_mapped_retained_gene.txt \
    -list2 sim_mapped_retained_gene.txt
```

In progress...instructions/code for creating reciprocal minimum transcript file from TranD outputs

We generated a reciprocal minimum transcript comparison file found [here](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/dmel617_dsim202_transcript_ortholog_file.csv) that classifies transcript pairs as putative transcript orthologs (TO), exon region overlaps (ERO), reciprocal minimum pairs (RMP), or no reciprocal minimum (NRM) in the other species. [See below](https://github.com/McIntyre-Lab/TranD/wiki/Drosophila-Species-Comparison-D.-melanogaster-vs.-D.-simulans#definitions-of-transcript-pair-classifications) for definitions of each classification.

## Definitions of transcript pair classifications
TO are defined by the following (on both sets of coordinates):
- are reciprocal minimums
- do not contain an IR event relative to the other
- have all overlapping exon regions
- a total of ≤ 15 nt difference between the pair across all alternative donors/acceptors

ERO are defined similarly as TO but contain > 15 nt difference across all alternative donors/acceptors.

RMP are defined similarly as ERO but with IR or some sort of exon difference between the reciprocal minimum pairs.

NRM are defined as having no reciprocal minimum on either set of coordinates.
