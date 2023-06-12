Below is a description of the method used to create a Transcript Model Map File within a single species and compare to long-read data.

***

**We define the Transcript Model Map as a set of 3 files:**
1) **Union annotation GTF File** - with one transcript model representing each unique junction chain (UJC) in the union of the two annotations
2) **Exon Region Group (ERG) GTF File** - with one transcript model representing each unique ERG, or set of overlapping exons, in the union of the annotations
3) **Transcript Model Map Key File** - associates and describes connected transcript models across the two annotations, including transcript distance metrics, union annotation identifiers, and ERG information

***

As an example we will compare the long read clustering methods ([FLAIR](https://github.com/BrooksLabUCSC/flair) and [IsoSeq3 cluster](https://github.com/PacificBiosciences/IsoSeq/blob/master/isoseq-clustering.md#step-4---clustering)) using _C. elegans_ Oxford Nanopore Technologies (ONT) long reads from L1 larval stage ([Roach, et al. 2020](https://genome.cshlp.org/content/30/2/299.full)).

# **Table of Contents**
- [Create Union Annotation](#Create-Union-Annotation)
    - [1. Identify UJC for first set of transcript models](1.-Identify-UJC-for-first-set-of-transcript-models)
    - [2. Identify UJC for second set of transcript models](2.-Identify-UJC-for-second-set-of-transcript-models)
    - [3. Make union annotation](3.-Make-union-annotation)
    - [4. Make union annotation key file](4.-Make-union-annotation-key-file)
- [Run TranD 2GTF pairwise](#Run-TranD-2GTF-pairwise)
- [Make Exon Region Groups (ERG)](#Make-Exon-Region-Groups-(ERG))
- [Make Transcript Model Map File](#Make-Transcript-Model-Map-File)


More detailed [documentation](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/celegans_ont_flair_vs_isoseq3/documentation/) and [scripts](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/celegans_ont_flair_vs_isoseq3/scripts/) are in the links provided.

For more information on how to run TranD, see the [User Guide](https://github.com/McIntyre-Lab/TranD/wiki/User-Guide).

For more information on how to run the various utilities used below, see the [Utility Descriptions](https://github.com/McIntyre-Lab/TranD/wiki/Utility-Descriptions-(with-Examples)).

The following example code can be run within the TranD conda environment. Instructions on how to create/activate this environment are [here](https://github.com/McIntyre-Lab/TranD/wiki/User-Guide#installation).

# Create Union Annotation

## 1. Identify UJC for first set of transcript models

To identify unique junction chains (UJC), use the TranD utility [id_ujc.py](https://github.com/McIntyre-Lab/TranD/blob/main/utilities/id_ujc.py):

```
python id_ujc.py \
    -g /path/to/input_flair.gtf \    # Input GTF file
    -x flair \                       # Prefix to use for transcript_id values for the representative UJC transcript models
    -o /path/to/output_directory \   # Output directory
    -p outputPrefix_flair            # Output file prefix
```

Note that the -x argument can be changed to any desired prefix for ujc_id transcript model names. In this example, we use "flair" so all UJC names will be "flair_[representative transcript]". The -p argument sets the prefix of the two output files that will be written to the directory provided in the -o argument.

The output of this step will be:
1. A GTF file of representative UJC transcript models (/path/to/output_directory/outputPrefix_flair_UJC.gtf)
2. A UJC key file of original FLAIR transcript model id values matched to the associated UJC id value (/path/to/output_directory/outputPrefix_flair_UJC_ID.csv)

## 2. Identify UJC for second set of transcript models

To identify unique junction chains (UJC), use the TranD utility [id_ujc.py](https://github.com/McIntyre-Lab/TranD/blob/ujc_util/utilities/id_ujc.py):

```
python id_ujc.py \
    -g /path/to/input_isoseq3.gtf \           # Input GTF file
    -x isoseq3 \                              # Prefix to use for transcript_id values for the representative UJC transcript models
    -o /path/to/output_directory \            # Output directory
    -p outputPrefix_isoseq3                   # Output file prefix
```

Note that the -t argument can be changed to any desired prefix for ujc_id transcript model names. This transcript model prefix MUST be different from the prefix used in the first step so that transcript models can be distinguished between the two annotations. In this example, we use "isoseq3" so all UJC names will be "isoseq3_[representative transcript]". The -p argument sets the prefix of the two output files that will be written to the directory provided in the -o argument.

The output of this step will be:
1. A GTF file of representative UJC transcript models (/path/to/output_directory/outputPrefix_isoseq3_UJC.gtf)
2. A UJC key file of original FLAIR transcript model id values matched to the associated UJC id value (/path/to/output_directory/outputPrefix_isoseq3_UJC_ID.csv)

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

## 4. Make union annotation key file

To make the union annotation key file that connects transcript model names from the original GTF files to the union UJC names following identification of UJC, we use the TranD utility [make_union_key_file.py](https://github.com/McIntyre-Lab/TranD/blob/main/utilities/make_union_key_file.py):

```
python make_union_key_file.py \
    -1 /path/to/output_directory/outputPrefix_flair_UJC_ID.csv \
    --name1 FLAIR \
    -2 /path/to/output_directory/outputPrefix_isoseq3_UJC_ID.csv \
    --name2 isoseq3 \
    -u /path/to/output_directory/flair_iso_union_UJC_ID.csv \
    -o /path/to/output_directory/flair_isoseq3_union_key.csv    
```
Note that there are the arguments --prefix1 and --prefix2 that can be used if an additional prefix is added to the UJC file after UJC identification (i.e., the UJC for each annotation were given the same prefix and an additional prefix was added to the GTF using the [add_prefix_gtf.py](https://github.com/McIntyre-Lab/TranD/blob/main/utilities/add_prefix_gtf.py). However, if the process above is used, then these prefix arguments should not be used.

# Run TranD 2GTF pairwise

Using the representative UJC transcript models of each annotation, get the pairwise distance metrics between all transcirpt pairs across the annotations

```
trand \
    path/to/output_directory/outputPrefix_flair_UJC.gtf \
    /path/to/output_directory/outputPrefix_isoseq3_UJC.gtf \
    -o /path/to/output_directory/TranD_2GTF_output \
    -1 FLAIR \
    -2 isoseq3 \
    -e pairwise \
    -p all \
    -f \
    -n 16
```

TranD 2 GTF pairwise is parallelized by pair, so increasing the cpu number used (-n) can lower runtime.

# Make Exon Region Groups (ERG)

Identify ERG, or groups of transcripts with overlapping exon regions, across the two annotations using the TranD utility [id_ERG.py](https://github.com/McIntyre-Lab/TranD/blob/id_ERG/utilities/id_ERG08ksb.py):

```
python id_ERG.py \
    -i /path/to/output_directory/TranD_2GTF_output/FLAIR_vs_isoseq3_pairwise_transcript_distance.csv \ ## TranD 2GTF pairwise distance output
    -g \                          ## Argument to output the GTF of representative ERG transcript models
    -p FLAIR_vs_isoseq3 \         ## Prefix for output files
    -o /path/to/output_directory  ## Path to output directory
```    

# Make Transcript Model Map File

To make the transcript model map file, we use the TranD utility [make_transcript_map.py](https://github.com/McIntyre-Lab/TranD/blob/main/utilities/make_transcript_map_02avn.py):

```
python $PROJ/scripts/make_transcript_map.py \
    -k /path/to/output_directory/flair_isoseq3_union_key.csv  \
    -d /path/to/output_directory/TranD_2GTF_output/FLAIR_vs_isoseq3_pairwise_transcript_distance.csv \
    -e /path/to/output_directory/FLAIR_vs_isoseq3_er_output.csv \
    --name1 FLAIR \
    --prefix1 FLAIR \
    --name2 isoseq3 \
    --prefix2 isoseq3 \
    -s 12 \
    -o /path/to/output_directory/flair_isoseq3_transcript_map.csv
```
The -s argument is for identifying transcript pairs between annotations with "small" nucleotide differences totaled across all alternative donor/acceptor sites. We use the average number of exons per gene (in the case of _C. elegans_ this is ~4, see [C. elegans reference annotation complexity](https://data.rc.ufl.edu/pub/mcintyre/trand/one_gtf/c_elegans_WBcel235.49/pairwise/transcriptome_complexity_counts.csv)) multiplied by the length of a codon (3). This results in a "small" difference threshold of 12 for the given example.


