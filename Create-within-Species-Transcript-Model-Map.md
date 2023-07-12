Below is a description of a pipeline used to create a Transcript Model Map within a single species and compare to long-read data.

***

**We define the Transcript Model Map as a set of 3 things:**
1) **Union annotation GTF File** - with one transcript model representing each unique junction chain (UJC) in the union of the two annotations
2) **Union Exon Region Group (ERG) Files** - including 3 key files for the GTF unique on gene, transcript, and ERG. Also, a GTF with one transcript model representing each unique ERG, or set of overlapping exons, in the union of the annotations.
3) **Pair Classification File** - associates and describes connected transcript models across the two annotations, with flags describing and classifying their relationship.

***

As an example, we will create a Transcript Model Map for _Drosophila melanogaster_ (mel) transcript models and _Drosophila simulans_ (sim) transcript models, which have been mapped to the mel genome. Note that all example data consists of only 22 genes. The example input files that are used at the beginning of the process can be found [here](https://github.com/McIntyre-Lab/TranD/tree/main/TMM_input). 

Note: mel2mel refers to the GTF with _D. melanogaster_ transcripts mapped onto teh _D. melanogaster_ genome. sim2mel to the GTF with _D. simulans_ transcripts mapped onto _D. melanogaster_ transcripts.

Below is a flowchart that indicates the overall process of the pipeline, and how each piece of the Transcript Model Map is created:

![Flowchart.](https://github.com/McIntyre-Lab/TranD/blob/main/docs/TMM_flowchart.png)


# **Table of Contents**
- [Create Union Annotation](#Create-Union-Annotation)
    - [1. Identify UJC for first set of transcript models](#1-identify-ujc-for-first-set-of-transcript-models)
    - [2. Identify UJC for second set of transcript models](#2-Identify-UJC-for-second-set-of-transcript-models)
    - [3. Make union annotation](#3-Make-union-annotation)
- [Generate Minimum Pairwise Distance Calculations](#generate-minimum-pairwise-distance-calculations)
- [Generate the Pair Classification File](#Generate-the-Pair-Classification-File)
- [Generate Pairwise Distance Calculations for Genes Unique to 1 GTF](#generate-pairwise-distance-calculations-for-genes-unique-to-1-gtf)
- [Create the Union ERG Files](#Create-the-Union-ERG-Files)
    - [Run id_ERG](#1-run-id_erg-on-the-pd-files)
    - [Concatenate ERG Output Files](#2-concatenate-erg-output-files)
- [Example Transcript Model Map](#Example-Transcript-Model-Map)

# Create Union Annotation

## 1. Identify UJC for first set of transcript models

As noted in the [Utility Descriptions](https://github.com/McIntyre-Lab/TranD/wiki/Utility-Descriptions-(with-Examples)#id_ujcpy), all transcripts with the same junction chain will be grouped under one representative transcript from the group known as the ujc_id.

To identify unique junction chains (UJC), use the TranD utility [id_ujc.py](https://github.com/McIntyre-Lab/TranD/blob/main/utilities/id_ujc.py):

```
python id_ujc.py \
    -g /path/to/input/mel2mel.gtf \  # Input GTF file
    -o /path/to/output_directory \   # Output directory
    -p mel2mel                       # Output file prefix
```

The -p argument sets the prefix of the two output files that will be written to the directory provided in the -o argument.

The output of this step will be:
1. A GTF file of representative UJC transcript models (/path/to/output_directory/mel2mel_UJC.gtf)
2. A UJC key file of original mel2mel transcript model id values matched to the associated UJC id value (/path/to/output_directory/mel2mel_UJC_ID.csv)


**Example Output:** [GTF](https://github.com/McIntyre-Lab/TranD/blob/main/TMM_output/union_annotation/mel2mel_UJC_ID.csv) and [CSV](https://github.com/McIntyre-Lab/TranD/blob/main/TMM_output/union_annotation/mel2mel_UJC_ID.csv).


## 2. Identify UJC for second set of transcript models

Repeat the above steps for the second set of transcript models.

```
python id_ujc.py \
    -g /path/to/input/sim2mel.gtf \  # Input GTF file
    -o /path/to/output_directory \   # Output directory
    -p sim2mel                       # Output file prefix
```

The -p argument sets the prefix of the two output files that will be written to the directory provided in the -o argument.

The output of this step will again be:
1. A GTF file of representative UJC transcript models (/path/to/output_directory/sim2mel_UJC.gtf)
2. A UJC key file of original mel2mel transcript model id values matched to the associated UJC id value (/path/to/output_directory/sim2mel_UJC_ID.csv)

**Example Output:** [GTF](https://github.com/McIntyre-Lab/TranD/blob/main/TMM_output/union_annotation/sim2mel_UJC_ID.csv) and [CSV](https://github.com/McIntyre-Lab/TranD/blob/main/TMM_output/union_annotation/sim2mel_UJC_ID.csv).

## 3. Make union annotation

To identify unique junction chains (UJC) across the annotations, concatenate the UJC GTF files from each annoation, creating the **Union Annotation**. Then use the TranD utility [id_ujc.py](https://github.com/McIntyre-Lab/TranD/blob/ujc_util/utilities/id_ujc.py) on it:

```
cat /path/to/output_directory/mel2mel_UJC.gtf \
    /path/to/output_directory/sim2mel_UJC.gtf \
    > /path/to/output_directory/mel2mel_sim2mel_UJC.gtf

python id_ujc.py \
    -g /path/to/output_directory/mel2mel_sim2mel_UJC.gtf \
    -o /path/to/output_directory \
    -p mel2mel_sim2mel_union
```

The output of this step will be a GTF file of representative UJC transcript models and a UJC key file of mel2mel UJC and sim2mel UJC transcript model id values matched to the associated union UJC id value.

**Example Output:** 
[Concatenated GTF](https://github.com/McIntyre-Lab/TranD/blob/main/TMM_output/union_annotation/mel2mel_sim2mel_UJC.gtf)

**After running id_ujc on the above file:**
[GTF](https://github.com/McIntyre-Lab/TranD/blob/main/TMM_output/union_annotation/mel2mel_sim2mel_union_UJC.gtf) and [CSV](https://github.com/McIntyre-Lab/TranD/blob/main/TMM_output/union_annotation/mel2mel_sim2mel_union_UJC_ID.csv).

# Generate Minimum Pairwise Distance Calculations

Using the representative UJC transcript models of each annotation (not the union annotation), get the pairwise distance metrics between all transcript pairs across the annotations.

```
trand \
    /path/to/output_directory/mel2mel_UJC.gtf \
    /path/to/output_directory/sim2mel_UJC.gtf \
    -o /path/to/output_directory/TranD_2GTF_output \
    -1 mel2mel \
    -2 sim2mel \
    -e pairwise \
    -p both \
    -f \
    -n 48      # Number of CPUs

```
Note: The order in which you input GTF files and their prefixes (`-1` and `-2`) creates a convention followed throughout the rest of the pipeline. mel2mel will be 'GTF1' and sim2mel will be 'GTF2.' We recommend to use an alphabetical order for these GTFs wherever they appear together, to maintain consistency througout the pipeline.

TranD 2 GTF pairwise is parallelized by pair, so increasing the cpu number used (-n) can lower runtime.

[**Example Output**](https://github.com/McIntyre-Lab/TranD/tree/main/TMM_output/TranD_2GTF_output)

The files output by TranD that are used in later steps are: the minimum pairwise distance (PD) file and the file listing genes that only appear in GTF1 or GTF2. These have been copied to a [different folder in the example output](https://github.com/McIntyre-Lab/TranD/tree/main/TMM_output/key_TranD_files) for ease of use.

# Generate the Pair Classification File

Input the PD file into the [pair_classification.py](https://github.com/McIntyre-Lab/TranD/blob/main/utilities/pair_classification.py) utility. This analyzes the pairs of transcripts in the PD file and classifies them into 3-4 possible groups:

- FSM: The transcripts are a complete match.
- ERS_wIR: The two transcripts are in the same exon region group (all of their exon regions overlap). There is an intron retention event within at least one transcript.
- ERS_noIR: The two transcripts are in the same exon region group and there is no intron retention.
    - Large: There is a nucleotide number difference between the two transcripts greater than the threshold entered (less similar).
    - Small: There is a nucleotide number difference between the two transcripts less than the threshold entered (more similar).
- NRM: The transcript pair is a non-reciprocal match.

The utility can be run as follows:
```
python pair_classification.py \
    -d /path/to/TranD/output/mel2mel_vs_sim2mel_minimum_pairwise_distance.csv \ # Input PD file
    -s 15 \                                                                     # The nucleotide threshold
    -o /path/to/output_directory/mel2mel_sim2mel_pair_classification.csv        # Path to output file.
```

The threshold (`-s`) is not required but allows for the distinction between a small and large transcript distance, as noted above. This threshold can be calculated by multiplying the number of nucleotides per codon (3) by the average number of exons per gene of the species. The mean number of exons per gene can be found in TranD output in the file `prefix_transcriptome_complexity_counts.csv` for both GTFs under the column `mean_exonPerGene`. For _Drosophila melanogaster_ this number is 5. Meaning the `-s` is 3*5, 15.

Please note that the output must be a path to a file, not a directory.

[**Example Output**](https://github.com/McIntyre-Lab/TranD/blob/main/TMM_output/mel2mel_sim2mel_pair_classification.csv)

# Generate Pairwise Distance Calculations for Genes Unique to 1 GTF

Genes that only appear in one of the GTFs will not be included in the minimum PD file. In order to create a more complete map, it is necessary to include these genes, which can be found in the TranD output as `prefix_gtf1_only.gtf` and `prefix_gtf2_only.gtf`. To include them, all that is necessary is to run TranD on these GTF files separately.

Note: It can be possible that there are no unique genes in either file (as it is for GTF2 in the example). If so, the "gtf_only" file will be empty, and this step will not be necessary.

```
trand \
    /path/to/TranD/output/mel2mel_vs_sim2mel_gtf1_only.gtf \
    -o /path/to/output_directory/TranD_GTF1_only_output \
    -e pairwise \
    -f \
    -n 48      # Number of CPUs

trand \
    /path/to/TranD/output/mel2mel_vs_sim2mel_gtf2_only.gtf \
    -o /path/to/output_directory/TranD_GTF2_only_output \
    -e pairwise \
    -f \
    -n 48      # Number of CPUs
```

The only key output from this is the PD file: [**Example Output**](https://github.com/McIntyre-Lab/TranD/blob/main/TMM_output/TranD_GTF1_only_output/pairwise_transcript_distance.csv).

# Create the Union ERG Files

## 1. Run id_ERG on the PD file(s)

Identify ERGs, or groups of transcripts with overlapping exon regions, across the two annotations using the TranD utility [id_ERG.py](https://github.com/McIntyre-Lab/TranD/blob/utilities/id_ERG.py):

```
python id_ERG.py \
    -i /path/to/TranD/output/mel2mel_vs_sim2mel_minimum_pairwise_transcript_distance.csv \ ## TranD 2GTF pairwise distance output
    -g \                          ## Argument to output the GTF of representative ERG transcript models
    -p mel_ref \                  ## Prefix for output files
    -o /path/to/output_directory  ## Path to output directory
    -ir Y                         ## Whether or not IR will exclude a transcript 
```

It is recommended to keep the intron retention (`-ir`) command as `Y` but this may change depending on usage. For more information about id_ERG and `-ir` check the [Utility Descriptions](https://github.com/McIntyre-Lab/TranD/wiki/Utility-Descriptions-(with-Examples)#id_ergpy).

Also, identify ERG for both gtf_only PDs created (if necessary):

```
python id_ERG.py \
    -i /path/to/TranD_GTF1_only/output/pairwise_transcript_distance.csv \ ## TranD 1GTF pairwise distance output
    -g \                          ## Argument to output the GTF of representative ERG transcript models
    -p only_mel \                 ## Prefix for output files
    -o /path/to/output_directory \  ## Path to output directory
    -ir Y \
    -w 1

python id_ERG.py \
    -i /path/to/TranD_GTF2_only/output/pairwise_transcript_distance.csv \ ## TranD 1GTF pairwise distance output
    -g \                          ## Argument to output the GTF of representative ERG transcript models
    -p only_sim \                 ## Prefix for output files
    -o /path/to/output_directory \  ## Path to output directory
    -ir Y \
    -w 2
```

Note that the prefixes for the output match the order of the GTFs as input into TranD initially. mel2mel is GTF1 and sim2mel is GTF2. It is recommended to sort the order of the two GTFs alphabetically, to create a consistent order for them (inputs, files, etc.). When running 1GTF TranD output in id_ERG to create a Transcript Model Map, make sure to use `-w #`. Use `-w 1` if using GTF1 only data and `-w 2` if using GTF2 only data. This creates the 'which_gtf' column which does not normally exist when using 1 GTF output; it is very useful to have this column when merging the ERG files together (more on this later).

These three commands will lead to the output of 4 files per PD file. They are as follows:
- prefix_xscript_output.csv, an ERG key file that is unique on transcript.
- prefix_gene_output.csv, an ERG key file that is unique on gene.
- prefix_erg_output.csv, an ERG key file that is unique on ERG.
- prefix_erg_gtf.gtf, a GTF with one transcript model representing each unique ERG.

**Example:**
Again, the example does not have any GTF2_only genes, so there are only two commands run:

```
# 2GTF
python id_ERG.py \
    -i /TranD/TMM_output/key_TranD_files/mel2mel_vs_sim2mel_minimum_pairwise_transcript_distance.csv \ 
    -g \
    -p mel_ref \
    -o TranD/TMM_output/ERG_output/2GTF \
    -ir Y 

#GTF1 only
python id_ERG.py \
    -i /TranD/TMM_output/TranD_GTF1_only_output/pairwise_transcript_distance.csv \ 
    -g \                         
    -p only_mel \                
    -o TranD/TMM_output/ERG_output/GTF1_only \
    -ir Y \
    -w 1
```
**Example Output:** [2GTF](https://github.com/McIntyre-Lab/TranD/tree/main/TMM_output/ERG_output/2GTF), [GTF1 Only](https://github.com/McIntyre-Lab/TranD/tree/main/TMM_output/ERG_output/GTF1_only)

## 2. Concatenate ERG Output Files
The only thing left to do is concatenate the output made using the 2GTF PD files and the output made using the "GTF Only" PD files to create the **Union ERG Files**:

```
# GTF
cat path/to/ERG/output/2GTF/mel_ref_erg_gtf.gtf \
    path/to/ERG/output/GTF1_only/only_mel_erg_gtf.gtf \
    path/to/ERG/output/GTF2_only/only_sim_erg_gtf.gtf \
    > path/to/ERG/output/union/mel_ref_union_erg_gtf.gtf

# XSCRIPT
cat path/to/ERG/output/2GTF/2GTF/mel_ref_xscript_output.csv \
    <(tail +2 path/to/ERG/output/2GTF/GTF1_only/only_mel_xscript_output.csv) \
    <(tail +2 path/to/ERG/output/2GTF/GTF2_only/only_sim_xscript_output.csv) \
    > path/to/ERG/output/union/mel_ref_union_xscript_output.csv

# GENE
cat path/to/ERG/output/2GTF/2GTF/mel_ref_gene_output.csv \
    <(tail +2 path/to/ERG/output/2GTF/GTF1_only/only_mel_gene_output.csv) \
    <(tail +2 path/to/ERG/output/2GTF/GTF2_only/only_sim_gene_output.csv) \
    > path/to/ERG/output/union/mel_ref_union_gene_output.csv

# ERG
cat path/to/ERG/output/2GTF/2GTF/mel_ref_erg_output.csv \
    <(tail +2 path/to/ERG/output/2GTF/GTF1_only/only_mel_erg_output.csv) \
    <(tail +2 path/to/ERG/output/2GTF/GTF2_only/only_sim_erg_output.csv) \
    > path/to/ERG/output/union/mel_ref_union_erg_output.csv
```

This will finalize the last piece of the transcript model map.

**Example:**
```
# GTF
cat TranD/TMM_output/ERG_output/2GTF/mel_ref_erg_gtf.gtf \
    TranD/TMM_output/ERG_output/GTF1_only/only_mel_erg_gtf.gtf \
    > TranD/TMM_output/ERG_output/union/mel_ref_union_erg_gtf.gtf

# XSCRIPT
cat /TranD/TMM_output/ERG_output/2GTF/mel_ref_xscript_output.csv \
     <(tail +2 /TranD/TMM_output/ERG_output/GTF1_only/only_mel_xscript_output.csv) \
     > /TranD/TMM_output/ERG_output/union/mel_ref_union_xscript_output.csv

# GENE
cat /TranD/TMM_output/ERG_output/2GTF/mel_ref_gene_output.csv \
     <(tail +2 /TranD/TMM_output/ERG_output/GTF1_only/only_mel_gene_output.csv) \
     > /TranD/TMM_output/ERG_output/union/mel_ref_union_gene_output.csv

# ERG
cat /TranD/TMM_output/ERG_output/2GTF/mel_ref_erg_output.csv \
     <(tail +2 ./TranD/TMM_output/ERG_output/GTF1_only/only_mel_erg_output.csv) \
     > /TranD/TMM_output/ERG_output/union/mel_ref_union_erg_output.csv
```
[**Example Output**](https://github.com/McIntyre-Lab/TranD/tree/main/TMM_output/ERG_output/union)

# Example Transcript Model Map
The entire example Transcript Model Map created using the above process can be found [here](https://github.com/McIntyre-Lab/TranD/tree/main/TMM_output/Transcript_Model_Map). 