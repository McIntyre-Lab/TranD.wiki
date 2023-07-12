Below is a description of the pipeline used to create a Transcript Model Map within a single species and compare to long-read data.

***

**We define the Transcript Model Map as a set of 3 files:**
1) **Union annotation GTF File** - with one transcript model representing each unique junction chain (UJC) in the union of the two annotations
2) **Union Exon Region Group (ERG) GTF File** - with one transcript model representing each unique ERG, or set of overlapping exons, in the union of the annotations
3) **Pair Classification File** - associates and describes connected transcript models across the two annotations, with flags describing and classifying their relationship.

***

As an example, we will create a Transcript Model Map for _Drosophila melanogaster_ (mel) transcript models and _Drosophila simulans_ (sim) transcript models, which have been mapped onto mel data. The example input referenced throughout the process can be found [here](). 

The process for creating these two GTF files can be found [here](https://google.com) (currently in progress).

Note: mel2mel refers to the GTF with _D. melanogaster_ transcripts mapped onto _D. melanogaster_ transcripts. sim2mel to the GTF with _D. simulans_ transcripts mapped onto _D. melanogaster_ transcripts.

Note: could still use flair/isoseq as an example?

Below is a flowchart that indicates the overall process of the pipeline, and how each piece of the Transcript Model Map is created:

![Flowchart.](https://github.com/McIntyre-Lab/TranD/blob/main/docs/TMM_flowchart.png)


# **Table of Contents**
- [Create Union Annotation](#Create-Union-Annotation)
    - [1. Identify UJC for first set of transcript models](1.-Identify-UJC-for-first-set-of-transcript-models)
    - [2. Identify UJC for second set of transcript models](2.-Identify-UJC-for-second-set-of-transcript-models)
    - [3. Make union annotation](3.-Make-union-annotation)
- [Run TranD 2GTF pairwise](#Run-TranD-2GTF-pairwise)
- [Make Exon Region Groups (ERG)](#Make-Exon-Region-Groups-(ERG))
- [Make Transcript Model Map File](#Make-Transcript-Model-Map-File)

# Create Union Annotation

## 1. Identify UJC for first set of transcript models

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

Example:

```
python id_ujc.py \
     -g TranD/TMM_input/mel2mel.gtf \
     -o TranD/TMM_output/ \
     -p mel2mel
```
[Example Output]()

(Note: The output folder has been organized to make it easier to see which step outputs which files. If following the example above all output will be together in the same folder.)

## 2. Identify UJC for second set of transcript models

To identify unique junction chains (UJC), use the TranD utility [id_ujc.py](https://github.com/McIntyre-Lab/TranD/blob/main/utilities/id_ujc.py):

```
python id_ujc.py \
    -g /path/to/input/sim2mel.gtf \  # Input GTF file
    -o /path/to/output_directory \   # Output directory
    -p sim2mel                       # Output file prefix
```

The -p argument sets the prefix of the two output files that will be written to the directory provided in the -o argument.

The output of this step will be:
1. A GTF file of representative UJC transcript models (/path/to/output_directory/sim2mel_UJC.gtf)
2. A UJC key file of original mel2mel transcript model id values matched to the associated UJC id value (/path/to/output_directory/sim2mel_UJC_ID.csv)

Example:

```
python id_ujc.py \
     -g TranD/TMM_input/sim2mel.gtf \
     -o TranD/TMM_output/ \
     -p sim2mel
```

[Example Output]()

## 3. Make union annotation

To identify unique junction chains (UJC) across the annotations, concatenate the UJC GTF files from each annoation, then use the TranD utility [id_ujc.py](https://github.com/McIntyre-Lab/TranD/blob/ujc_util/utilities/id_ujc.py):

```
cat /path/to/output_directory/outputPrefix_flair_UJC.gtf \
    /path/to/output_directory/outputPrefix_isoseq3_UJC.gtf \
    > /path/to/output_directory/outputPrefix_flair_iso_ujc_cat.gtf

python id_ujc.py \
    -g /path/to/output_directory/outputPrefix_flair_iso_ujc_cat.gtf \
    -x tr \
    -o /path/to/output_directory \
    -p flair_iso_union
```
Note that the UJC transcript model prefix used here is a general "tr" which will be used in the names of the union annotation UJC transcript models.

The output of this step will be a GTF file of representative UJC transcript models and a UJC key file of FLAIR UJC and IsoSeq3 cluster UJC transcript model id values matched to the associated union UJC id value.

