Below is a description of the method used to create a Transcript Model Map File within a single species and compare to long-read data.

As an example we will compare the long read clustering methods ([FLAIR](https://github.com/BrooksLabUCSC/flair) and [IsoSeq3 cluster](https://github.com/PacificBiosciences/IsoSeq/blob/master/isoseq-clustering.md#step-4---clustering)) using _C. elegans_ Oxford Nanopore Technologies (ONT) long reads from L1 larval stage ([Roach, et al. 2020](https://genome.cshlp.org/content/30/2/299.full)).

More detailed [documentation](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/celegans_ont_flair_vs_isoseq3/documentation/) and [scripts](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/celegans_ont_flair_vs_isoseq3/scripts/) are in the links provided.

For more information on how to run TranD, see the [User Guide](https://github.com/McIntyre-Lab/TranD/wiki/User-Guide).

The following example code can be run within the TranD conda environment. Instructions on how to create/activate this environment are [here](https://github.com/McIntyre-Lab/TranD/wiki/User-Guide#installation).

# Create Union Annotation

## 1. Identify UJC for FLAIR transcript models

To identify unique junction chains (UJC), use the TranD utility [id_ujc_07avn.py](https://github.com/McIntyre-Lab/TranD/blob/ujc_util/utilities/id_ujc_07avn.py):

```
python id_ujc_07avn.py \
    -i /path/to/input_flair.gtf \
    -t flair \
    -o /path/to/output_directory \
    -p outputPrefix_flair
```

Note that the -t argument can be changed to any desired prefix for ujc_id transcript model names. In this example, we use "flair" so all UJC will be names will be "flair_[gene_id]_#". The -p argument sets the prefix of the two output files that will be written to the directory provided in the -o argument.

The output of this step will be a GTF file of representative UJC transcript models and a UJC key file of original FLAIR transcript model id values matched to the associated UJC id value.

## 2. Identify UJC for IsoSeq3 cluster transcript models

To identify unique junction chains (UJC), use the TranD utility [id_ujc_07avn.py](https://github.com/McIntyre-Lab/TranD/blob/ujc_util/utilities/id_ujc_07avn.py):

```
python id_ujc_07avn.py \
    -i /path/to/input_isoseq3cluster.gtf \
    -t isoseq3 \
    -o /path/to/output_directory \
    -p outputPrefix_isoseq3
```

Note that the -t argument can be changed to any desired prefix for ujc_id transcript model names. This transcript model prefix MUST be different from the prefix used in the first step so that transcript models can be distinguished between the two annotations. In this example, we use "isoseq3" so all UJC will be names will be "isoseq3[gene_id]_#". The -p argument sets the prefix of the two output files that will be written to the directory provided in the -o argument.

The output of this step will be a GTF file of representative UJC transcript models and a UJC key file of original IsoSeq3 cluster transcript model id values matched to the associated UJC id value.

## 3. Identify UJC between FLAIR and IsoSeq3 cluster UJC

To identify unique junction chains (UJC) across the annotations, concatenate the UJC GTF files from each annoation, then use the TranD utility [id_ujc_07avn.py](https://github.com/McIntyre-Lab/TranD/blob/ujc_util/utilities/id_ujc_07avn.py):

```
cat /path/to/output_directory/outputPrefix_flair_UJC.gtf \
    /path/to/output_directory/outputPrefix_isoseq3_UJC.gtf \
    > /path/to/output_directory/outputPrefix_flair_iso_ujc_cat.gtf

python id_ujc_07avn.py \
    -i /path/to/output_directory/outputPrefix_flair_iso_ujc_cat.gtf \
    -t tr \
    -o /path/to/output_directory \
    -p flair_iso_union
```
Note that the UJC transcript model prefix used here is a general "tr" which will be used in the names of the union annotation UJC transcript models.

The output of this step will be a GTF file of representative UJC transcript models and a UJC key file of FLAIR UJC and IsoSeq3 cluster UJC transcript model id values matched to the associated union UJC id value.

## 4. Make union annotation key file

To make the union annotation key file that connects transcript model names from the original GTF files to the union UJC names following identification of UJC, we use the TranD utility [make_union_key_file.py](https://github.com/McIntyre-Lab/TranD/blob/main/utilities/make_union_key_file.py):

```
python make_union_key_file.py \
    -1 /path/to/output_directory/outputPrefix_flair_UJC.csv \
    --name1 FLAIR \
    -2 /path/to/output_directory/outputPrefix_isoseq3_UJC.csv \
    --name2 isoseq3 \
    -u /path/to/output_directory/flair_iso_union_UJC.csv \
    -o /path/to/output_directory/flair_isoseq3_union_key.csv    
```
Note that there are the arguments --prefix1 and --prefix2 that can be used if an additional prefix is added to the UJC file after UJC identification (i.e., the UJC for each annotation were given the same prefix and an additional prefix was added to the GTF using the [add_prefix_gtf.py](https://github.com/McIntyre-Lab/TranD/blob/main/utilities/add_prefix_gtf.py). However, if the process above is used, then these prefix arguments should not be used.

# Run TranD 2GTF pairwise on FLAIR and IsoSeq3

Using the representative UJC transcript models of each annotation, get the pairwise distance metrics between all transcirpt pairs across the annotations

```
trand \
    path/to/output_directory/outputPrefix_flair_UJC.gtf \
    /path/to/output_directory/outputPrefix_isoseq3_UJC.gtf \
    -o /path/to/output_directory/TranD_2GTF_output \
    -1 FLAIR \
    -2 isoseeq3 \
    -e pairwise \
    -p all \
    -f \
    -n 16
```

TranD 2 GTF pairwise is parallelized by pair, so increasing the cpu number used (-n) can lower runtime.


# Make Transcript Model Map File

To make the transcript model map file, we use the TranD utility [make_transcript_map.py](https://github.com/McIntyre-Lab/TranD/blob/main/utilities/make_transcript_map_02avn.py):

```
python $PROJ/scripts/make_transcript_map.py \
    -k /path/to/output_directory/flair_isoseq3_union_key.csv  \
    -d /path/to/output_directory/TranD_2GTF_output/FLAIR_vs_isoseq3_pairwise_transcript_distance.csv \
    --name1 FLAIR \
    --prefix1 FLAIR \
    --name2 isoseq3 \
    --prefix2 isoseq3 \
    -s 12 \
    -o /path/to/output_directory/flair_isoseq3_transcript_map.csv
```
The -s argument is for identifying transcript pairs between annotations with "small" nucleotide differences totaled across all alternative donor/acceptor sites. We use the average number of exons per gene (in the case of _C. elegans_ this is ~4, see [C. elegans reference annotation complexity](https://data.rc.ufl.edu/pub/mcintyre/trand/one_gtf/c_elegans_WBcel235.49/pairwise/transcriptome_complexity_counts.csv)) multiplied by the length of a codon (3). This results in a "small" difference threshold of 12 for the given example.

# Identify long-read data support for transcript models
To be added...

