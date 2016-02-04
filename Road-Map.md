### Pending Upgrades:
- SGE support should be default, --noSGE should disable __all qsub commands__ in the pipeline
- a taxid blacklist default file as part of resources/
- ART simulations for microbial fastq files as part of a testing framework (microbial genomes will live in resources/)
- flesh out pandora.py {simulate, remap, aggregate}

### Dark Matter:
- perhaps use blastx / blastp / orfinder mix to nominate interesting ORFs
- motif recurrence across detected ORFs

### Microbial Annotation and Multi-Sample Aggregation:
- store a copy of patric database in resources/ for bacterial traits
- define host endogenous retrovirus loci to be quantified at host_separation stage
- "aggregate" will condense the information from individual runs into a single table with a fixed set of features:
    1. total reads
    2. non-human reads
    3. HERV reads
    4. viral load
    5. bacterial load
    6. recurrent unknown AA motifs (comma separated) 
