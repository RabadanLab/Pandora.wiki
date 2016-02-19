### Pending Upgrades:
- more graceful exiting in the following cases:
 - no unmapped reads after star or after bowtie2
 - no contigs pass length threshold after trinity
- megablast the orphan unmapped reads which don't map to the assembly. sub-command = "pandora salvage"
- consider making a slurm flag for users with no SGE
- count gene features in the host map bam file for pathway quantification - e.g., innate immunity, hypoxia. this requires a custom GTF file be added to resources/ and a software dependency for the featureCounts program
- if possible, define HERV loci to be quantified at host_separation stage
- home rolled orf detection and in silico translation -> blastp; this is the new discovery step
 - open question of how to analyze orfs_noblastp.fasta (k-mer composition)

### Multi-Sample Aggregation:
- "pandora aggregate" will condense the information from individual runs into a single table with a fixed set of features:
 - total reads
 - number of non-human reads
 - summary stats of the contig distribution
 - viral load, # viral taxa
 - bacterial load, # bacterial taxa
 - breakdown of aerobic / facultative / anaerobic bacteria
 - breakdown of gram positive / negative bacteria
 - recurrent AA motifs from discovery orfs_noblastp.fasta (comma separated list of motif_id's)
- explore correlations between host expression and microbial summary features

### Scientific Hygiene
- design a 2D calibration panel to promote intuition about sensitivity vs. load vs. genome size etc.
- how to give a probabilistic assignment of taxa present?