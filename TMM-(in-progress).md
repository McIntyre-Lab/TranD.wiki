Below is a description of the pipeline used to create a Transcript Model Map within a single species and compare to long-read data.

***

**We define the Transcript Model Map as a set of 3 files:**
1) **Union annotation GTF File** - with one transcript model representing each unique junction chain (UJC) in the union of the two annotations
2) **Union Exon Region Group (ERG) GTF File** - with one transcript model representing each unique ERG, or set of overlapping exons, in the union of the annotations
3) **Pair Classification File** - associates and describes connected transcript models across the two annotations, with flags describing and classifying their relationship.

***

As an example, we will create a Transcript Model Map for _Drosophila melanogaster_ (mel) transcript models and _Drosophila simulans_ (sim) transcript models, which have been mapped onto mel data. The example input files that are used at the beginning of the process can be found [here](https://github.com/McIntyre-Lab/TranD/tree/main/TMM_input). 

The process for creating these two GTF files can be found [here](https://google.com) (currently in progress).

Note: mel2mel refers to the GTF with _D. melanogaster_ transcripts mapped onto _D. melanogaster_ transcripts. sim2mel to the GTF with _D. simulans_ transcripts mapped onto _D. melanogaster_ transcripts.

Below is a flowchart that indicates the overall process of the pipeline, and how each piece of the Transcript Model Map is created:

![Flowchart.](https://github.com/McIntyre-Lab/TranD/blob/main/docs/TMM_flowchart.png)


# **Table of Contents**
- [Create Union Annotation](#Create-Union-Annotation)
    - [1. Identify UJC for first set of transcript models](1.-Identify-UJC-for-first-set-of-transcript-models)
    - [2. Identify UJC for second set of transcript models](2.-Identify-UJC-for-second-set-of-transcript-models)
    - [3. Make union annotation](3.-Make-union-annotation)
- [Run TranD 2GTF pairwise](#Run-TranD-2GTF-pairwise)
- [Run Pair Classification] (#Run-Pair-Classification)
- [Make Exon Region Groups (ERG)](#Make-Exon-Region-Groups-(ERG))
- [Make Transcript Model Map File](#Make-Transcript-Model-Map-File)

# Create Union Annotation

## 1. Identify UJC for first set of transcript models

As noted in the [Utility Descriptions](https://github.com/McIntyre-Lab/TranD/wiki/Utility-Descriptions-(with-Examples)#id_ujcpy), all transcripts with the same junction chain will be grouped under one representative transcript from the group. This is the ujc_id.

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

**Example:**

```
python id_ujc.py \
     -g TranD/TMM_input/mel2mel.gtf \
     -o TranD/TMM_output/union_annotation \
     -p mel2mel
```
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

**Example:**

```
python id_ujc.py \
     -g TranD/TMM_input/sim2mel.gtf \
     -o TranD/TMM_output/union_annotation \
     -p sim2mel
```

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

**Example:** 
```
cat TranD/TMM_output/union_annotation/mel2mel_UJC.gtf \
    TranD/TMM_output/union_annotation/sim2mel_UJC.gtf \
    > TranD/TMM_output/union_annotation/mel2mel_sim2mel_UJC.gtf

python id_ujc.py \
    -g TranD/TMM_output/union_annotation/mel2mel_sim2mel_UJC.gtf \
    -o TranD/TMM_output/union_annotation \
    -p mel2mel_sim2mel_union
```

**Example Output:** 
[Concatenated GTF](https://github.com/McIntyre-Lab/TranD/blob/main/TMM_output/union_annotation/mel2mel_sim2mel_UJC.gtf)

**After running id_ujc on the above file:**
[GTF](https://github.com/McIntyre-Lab/TranD/blob/main/TMM_output/union_annotation/mel2mel_sim2mel_union_UJC.gtf) and [CSV](https://github.com/McIntyre-Lab/TranD/blob/main/TMM_output/union_annotation/mel2mel_sim2mel_union_UJC_ID.csv).

# Run TranD 2GTF pairwise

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

TranD 2 GTF pairwise is parallelized by pair, so increasing the cpu number used (-n) can lower runtime.

**Example:**
```
trand \
    /Trand/TMM_output/union_annotation/mel2mel_UJC.gtf \
    /Trand/TMM_output/union_annotation/sim2mel_UJC.gtf \
    -o /Trand/TMM_output/TranD_2GTF_output \
    -1 mel2mel \
    -2 sim2mel \
    -e pairwise \
    -p both \
    -f \
    -n 8
```

[**Example Output**](https://github.com/McIntyre-Lab/TranD/tree/main/TMM_output/TranD_2GTF_output)

The files output by TranD that are used in later steps are: the minimum pairwise distance file (PD) and the file listing genes that only appear in GTF 1 or GTF 2. These have been copied to a [different folder in the example output](https://github.com/McIntyre-Lab/TranD/tree/main/TMM_output/key_TranD_files) for file literacy.

# Generate the Pair Classification File

Using the [pair_classification.py](https://github.com/McIntyre-Lab/TranD/blob/main/utilities/pair_classification.py) utility

