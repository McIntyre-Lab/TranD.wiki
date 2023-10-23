# Single GTF TranD
This data was computed from pairwise and full gene transcript complements in a single GTF file.

* A. carolinensis - AnoCar2.0
([Input GTF](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/090/745/GCF_000090745.1_AnoCar2.0/GCF_000090745.1_AnoCar2.0_genomic.gtf.gz))
([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/one_gtf/a_carolinensis_AnoCar2.0))

* C. elegans - Ensembl WBcel235.49
([Input GTF](http://ftp.ensemblgenomes.org/pub/metazoa/release-49/gtf/caenorhabditis_elegans/Caenorhabditis_elegans.WBcel235.49.gtf.gz))
([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/one_gtf/c_elegans_WBcel235.49))

* D. rerio - GRCz11
([Input GTF](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/002/035/GCF_000002035.6_GRCz11/GCF_000002035.6_GRCz11_genomic.gtf.gz))
([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/one_gtf/d_rerio_GRCz11))

* D. melanogaster - FlyBase r6.17
([Input GTF](https://ftp.flybase.net/releases/FB2017_04/dmel_r6.17/gtf/dmel-all-r6.17.gtf.gz))
([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/one_gtf/d_melanogaster_6.17))

* D. melanogaster - FlyBase r6.50 ([Input GTF](https://ftp.flybase.net/releases/FB2023_01/dmel_r6.50/gtf/dmel-all-r6.50.gtf.gz))
([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/one_gtf/d_melanogaster_6.50))

* D. simulans - FlyBase r2.02
([Input GTF](https://ftp.flybase.net/releases/FB2017_04/dsim_r2.02/gtf/dsim-all-r2.02.gtf.gz))
([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/one_gtf/d_simulans_2.02))

* G. gallus - GRCg7b
([Input GTF](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/016/699/485/GCF_016699485.2_bGalGal1.mat.broiler.GRCg7b/GCF_016699485.2_bGalGal1.mat.broiler.GRCg7b_genomic.gtf.gz))
([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/one_gtf/g_gallus_GRCg7b))

* H. sapiens - GRch38.p14
([Input GTF](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/405/GCF_000001405.40_GRCh38.p14/GCF_000001405.40_GRCh38.p14_genomic.gtf.gz))
([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/one_gtf/h_sapiens_GRch38p14))

* M. musculus - GRCm39
([Input GTF](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/001/635/GCF_000001635.27_GRCm39/GCF_000001635.27_GRCm39_genomic.gtf.gz))
([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/one_gtf/m_musculus_GRCm39))

* X. laevis - v10.1
([Input](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/017/654/675/GCF_017654675.1_Xenopus_laevis_v10.1/GCF_017654675.1_Xenopus_laevis_v10.1_genomic.gtf.gz))
([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/one_gtf/x_laevis_10.1))

* Z. mays - B73v4
([Input GTF](http://ftp.ensemblgenomes.org/pub/plants/release-41/gtf/zea_mays/Zea_mays.B73_RefGen_v4.41.gtf.gz))
([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/one_gtf/z_mays_B73v4))

* Z. mays - B73v5
([Input GTF](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/902/167/145/GCF_902167145.1_Zm-B73-REFERENCE-NAM-5.0/GCF_902167145.1_Zm-B73-REFERENCE-NAM-5.0_genomic.gtf.gz))
([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/one_gtf/z_mays_B73v5))

# Two GTF TranD
This data was computed from pairwise comparisons between genes in two GTF files. Transcripts are compared for each gene pair.

* Human hg38 RefSeq vs. Ensembl (RefSeq Input [GTF](https://ftp.ncbi.nlm.nih.gov/genomes/refseq/vertebrate_mammalian/Homo_sapiens/annotation_releases/109.20210514/GCF_000001405.39_GRCh38.p13/GCF_000001405.39_GRCh38.p13_genomic.gtf.gz) [Assembly Report](https://ftp.ncbi.nlm.nih.gov/genomes/refseq/vertebrate_mammalian/Homo_sapiens/annotation_releases/109.20210514/GCF_000001405.39_GRCh38.p13/GCF_000001405.39_GRCh38.p13_assembly_report.txt)) (Ensembl Input [GTF](http://ftp.ensembl.org/pub/release-104/gtf/homo_sapiens/Homo_sapiens.GRCh38.104.chr_patch_hapl_scaff.gtf.gz)) ([Method](https://github.com/McIntyre-Lab/TranD/wiki/Human-Annotation-Comparison-(RefSeq-vs.-Ensembl))) ([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/human_hg38_refseq_vs_ensembl/))

* D. melanogaster r6.17 vs. D. simulans r2.02 (D. melanogaster [GTF](https://ftp.flybase.net/releases/FB2017_04/dmel_r6.17/gtf/dmel-all-r6.17.gtf.gz) [FASTA](https://ftp.flybase.net/releases/FB2017_04/dmel_r6.17/fasta/dmel-all-chromosome-r6.17.fasta.gz)) (D. simulans [GTF](https://ftp.flybase.net/releases/FB2017_04/dsim_r2.02/gtf/dsim-all-r2.02.gtf.gz) [FASTA](https://ftp.flybase.net/releases/FB2017_04/dsim_r2.02/fasta/dsim-all-chromosome-r2.02.fasta.gz)) ([Ortholog annotation](https://ftp.flybase.net/releases/FB2017_04/precomputed_files/orthologs/dmel_orthologs_in_drosophila_species_fb_2017_04.tsv.gz)) ([Method](https://github.com/McIntyre-Lab/TranD/wiki/Drosophila-Species-Comparison-(D.-melanogaster-vs.-D.-simulans))) ([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dmel617_vs_dsim202/))

* D. melanogaster PacBio FLAIR vs. IsoSeq3 cluster (Raw Data - pending) (IsoSeq3 cluster [GTF](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dros_pb_flair_vs_isoseq3/mel_2_mel_isoseq3cluster_consolidated_transcriptome.gtf)) (FLAIR [GTF](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dros_pb_flair_vs_isoseq3/mel_2_mel_flair_consolidated_transcriptome.gtf)) ([Method](https://github.com/McIntyre-Lab/TranD/wiki/Long-read-Method-Comparison-(Drosophila-PacBio))) ([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dros_pb_flair_vs_isoseq3/TranD_consol_isoseq3cluster_vs_FLAIR_mel_2_mel/))

* D. simulans PacBio FLAIR vs. IsoSeq3 cluster (Raw Data - pending) (IsoSeq3 cluster [GTF](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dros_pb_flair_vs_isoseq3/sim_2_sim_isoseq3cluster_consolidated_transcriptome.gtf)) (FLAIR [GTF](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dros_pb_flair_vs_isoseq3/sim_2_sim_flair_consolidated_transcriptome.gtf)) ([Method](https://github.com/McIntyre-Lab/TranD/wiki/Long-read-Method-Comparison-(Drosophila-PacBio))) ([TranD Output](https://data.rc.ufl.edu/pub/mcintyre/trand/two_gtf/dros_pb_flair_vs_isoseq3/TranD_consol_isoseq3cluster_vs_FLAIR_sim_2_sim/))

# Transcript Model Map

* D. mel reference transcripts and D. sim reference transcripts to D. mel reference
(https://data.rc.ufl.edu/pub/mcintyre/trand)/trand/mel_TMM)
* D. mel reference transcripts and D. sim reference transcriptst to D. sim reference 
(https://data.rc.ufl.edu/pub/mcintyre/trand)/trand/sim_TMM)
* Union file linking D. mel reference to D. sim reference 
(https://data.rc.ufl.edu/pub/mcintyre/trand)/trand/dros_melRef_simRef_union_map.csv)

# TranD Runtime Chart
The below table contains more thorough runtimes for some of the above pre-computed output. Use this to predict how much memory/time and how many CPUs will be necessary for running TranD.
