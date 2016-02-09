### Pending Upgrades:
- [DONE] set taxid blacklist to the file in resources/ as a default, eliminating flag
- discard bamUtil dependency
- ART simulation of a mixed microbe sample that lives in resources/ and will serve as a test file
- count gene features in the host map bam file for pathway quantification - e.g., innate immunity
- use blastx -> orfinder sequence to replace prodigal - prodigal only works for prokaryotic genomes - wrong tool
- consider making a slurm flag for users with no SGE
- blast the 'orphans' - unmapped reads which don't map to the assembly. Possibly implement as sub-command

### Microbial Annotation and Multi-Sample Aggregation:
- store a copy of PATRIC database in resources/ for bacterial traits
- store a copy of ViPR database in resources/ for viral traits
- define host endogenous retrovirus loci to be quantified at host_separation stage
- "aggregate" will condense the information from individual runs into a single table with a fixed set of features (brainstorming):
 - total reads
 - non-human reads
 - HERV (Human Endogenous retroviruses) reads - create a herv.bed from a Refseq HERV reference simulated reads
 - viral load
 - bacterial load
 - proportions of aerobic / facultative / anaerobic bacteria (patric)
 - proportions of gram positive / negative bacteria (patric)
 - recurrent unknown AA motifs (comma separated) (orfinder)