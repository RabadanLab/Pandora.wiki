### Pending Upgrades:
 - SGE support should be default, --noSGE should disable __all qsub commands__ in the pipeline
- set taxid blacklist to the file in resources/
- ART simulation of a mixed microbe sample that lives in resources/ and will serve as a test file
- flesh out pandora.py {remap, aggregate}
- use blastx -> orfinder sequence to replace prodigal

### Microbial Annotation and Multi-Sample Aggregation:
- store a copy of patric database in resources/ for bacterial traits
- define host endogenous retrovirus loci to be quantified at host_separation stage
- "aggregate" will condense the information from individual runs into a single table with a fixed set of features:
    - total reads
    - non-human reads
    - HERV reads
    - viral load
    - bacterial load
    - proportions of aerobic / facultative / anaerobic bacteria
    - proportions of gram positive / negative bacteria
    - recurrent unknown AA motifs (comma separated)