
Below is a description of various utilities that can be used independently, either using part of TranD output data or creating files that would be useful in conjunction with TranD analysis.

TranD installation is required to use each of these utilities. For information on how to run and install TranD, see the [User Guide](https://github.com/McIntyre-Lab/TranD/wiki/User-Guide).

# **Utility List**
**GTF Alteration**

- [Add Prefix to GTF](#add_prefix_gtfpy)
- [Correct gene_id in GffCompare GTF](#correct_gffcompare_gtf_gene_idpy)
- [Subset GTF](#subset_gtfpy)

***

**Unique Junction Chains (UJCs)**

- [Identify UJCs](#id_ujcpy)
- [Count UJCs](#count_ujcpy)
- [Identify **and** Count UJCs](#count_readspy)
- [Make Union Key File](#make_union_key_file)

***

**TranD Output Analysis**

- [Subset TranD Pairwise Transcript Distance File](#subset_trand_pairwise_transcript_distancepy)
- [Identify Exon Region Groups (ERGs)](#id_ergpy)
- [Make Transcript Map](#make_transcript_mappy)

***

**Plotting**
- [Plot Pairs Without Reciprocal Minimums (Extras)](#plot_extra_min_pair_upsetpy)
- [Plot from TranD Output Files](#plot_trand_from_output_filespy)
- [Ignore Alternative Splicing Type](#ignore_as_typepy)

***

## add_prefix_gtf.py

**Overview:** A utility designed to add a prefix to either the gene_ids or transcript_ids of a GTF file.


**Typical Usage:**

```
python add_prefix_gtf.py \
     -g /path/to/input_gtf.gtf \        # Input GTF 
     -t transcript_id \                 # OR gene_id 
     -p tr \                            # Prefix to be added 
     -o /path/to/output_gtf.gtf         # Name and path of desired output file
```

Notes: 
- The first two attributes of the GTF file must be transcript_id and gene_id, in any order.
- The default -t (id type) is transcript_id.

**Examples:**
[Sample Input](https://github.com/McIntyre-Lab/TranD/blob/main/utility_input/dmel-all-r6.17.gtf) | 
[Sample Output](https://github.com/McIntyre-Lab/TranD/blob/main/utility_output/GTF_Alteration/add_prefix_example.gtf)

Sample output generated using the following command:

```
python Trand/utilities/add_prefix_gtf.py \
     -g TranD/utility_input/dmel-all-r6.17.gtf \
     -t transcript_id \
     -p pre \
     -o TranD/utility_output/GTF_Alteration/add_prefix_example.gtf 
```

## correct_gffcompare_GTF_gene_id.py

## subset_gtf.py

## subset_trand_pairwise_transcript_distance.py 

## id_ujc.py

## count_ujc.py

## count_reads.py 

## make_union_key_file.py

## id_ERG.py
**Overview:** A utility designed to add a 

**Typical Usage:**

**Additional Arguments:**

**Examples:**

**Known Error Triggers:**
## make_transcript_map.py

## plot_extra_min_pair_upset.py

## plot_trand_from_output_files.py

## ignore_AS_type.py



