# PROJECT_PHAGE_H.md

> **Project:** Phage H / `vB_PspS_OBPAh1`
>
> **Purpose of this file:** Durable project context for humans and coding agents (especially OpenAI Codex).
>
> **Last updated:** 2026-08-13 (Asia/Tokyo)
>
> **Status rule:** When older notes conflict with this file, use this file unless newer raw data or an explicit user instruction supersedes it.

---

## 0. Instructions for Codex / coding agents

Read this file **before modifying, generating, or debugging any script in this repository**.

### Mandatory behavior

1. Treat the scientific facts and status labels in this file as the current project baseline.
2. Do **not** silently replace confirmed project-specific values with general biological assumptions.
3. Distinguish clearly between:
   - `CONFIRMED`: supported by the project's analyses/data;
   - `COMPUTATIONAL PREDICTION`: bioinformatic inference, not wet-lab validation;
   - `HYPOTHESIS`: biological interpretation that must not be written as established fact;
   - `TODO`: work not yet finalized.
4. Do not reintroduce superseded conclusions listed in **Section 15**.
5. Never modify raw sequencing data, original assemblies, or original program outputs unless the user explicitly requests it.
6. For scripts:
   - preserve existing HPC paths unless the user requests a migration;
   - prefer reproducible command-line workflows;
   - use `set -euo pipefail` in Bash unless there is a specific reason not to;
   - record software versions;
   - make output directories explicit;
   - avoid destructive commands by default;
   - do not overwrite existing scientific outputs unless explicitly requested.
7. Before changing an existing analysis pipeline, explain what scientific result the change may alter.
8. Do not infer that a job completed merely because a script was submitted. Verify outputs/logs when available.
9. Do not confuse this project with the user's aquaculture, HoloFish, coho salmon, tilapia, or Osaka Bay PA/FL metagenome projects.
10. When uncertain whether a value is current, search the repository for the newest analysis/output rather than guessing.

### Scientific writing boundary

The following wording distinctions are mandatory:

- Use **putative Mom-family protein** for CDS_0054.
- Use **predicted recognition motif** for RMSFinder/REBASE-derived motifs.
- Do not state that OB-PA-H itself has a Type II RM system; its WGS is unavailable.
- Do not state that Mom protects Phage H from host restriction as a demonstrated mechanism.
- Do not describe predicted methylation motifs as experimentally measured.
- Do not describe CDS_0054 enzymatic activity as experimentally validated.

---

# 1. Project identity

## Phage

- Formal name: **Pseudoalteromonas phage `vB_PspS_OBPAh1`**
- Short project name: **Phage H**
- Host: **Pseudoalteromonas sp. OB-PA-H**
- Environmental context: Osaka Bay, particle-associated host
- Phage isolation date in current project record: **2025-09-30**

## Current manuscript concept

Working title:

> **Genomic characterization of a novel Pseudoalteromonas phage vB_PspS_OBPAh1 encoding putative DNA modification genes and infecting a particle-associated host isolated from Osaka Bay**

Core scientific story:

1. isolate a divergent Pseudoalteromonas phage from a particle-associated host;
2. characterize its genome;
3. identify a DNA-modification-associated region containing a Mom-like protein and DNA methyltransferase;
4. strengthen the Mom assignment using HHpred and AlphaFold structural comparison to experimentally solved Mu Mom;
5. establish genomic novelty using multiple comparative-genomics approaches;
6. characterize antiviral-defense diversity in closely related Pseudoalteromonas genomes;
7. discuss a possible evolutionary relationship between phage DNA modification and variable bacterial restriction pressure.

This final connection is a **hypothesis**, not a demonstrated host-phage mechanism.

---

# 2. Current genome baseline

## CONFIRMED current values

- Genome length: **41,548 bp**
- G+C content: **40.0%**
- CDS: **81**
- tRNA: **0 detected**
- tmRNA: **0 detected**
- CRISPR array: **0 detected**
- virulence-factor hits: **0 detected**
- antimicrobial-resistance genes: **0 detected**

Functional categories include:

- head and DNA packaging
- tail
- lysis
- DNA/RNA/nucleotide metabolism
- DNA modification
- other
- hypothetical / unknown-function proteins

### Main software baseline

- fastp **v0.23.4**
- metaSPAdes / SPAdes **v3.15.4**
- CheckV **v1.0.1**
- Prodigal **v2.6.3**
- Pharokka **v1.14.6**
- tRNAscan-SE
- DIAMOND **v2.1.11** used in IMG/VR-related protein searches
- MAFFT / trimAl / IQ-TREE used in protein phylogeny workflows
- vConTACT2, VIRIDIC, OrthoFinder used in comparative genomics

When editing Methods-generating scripts, retain version reporting where possible.

---

# 3. CDS_0001 / genome-boundary issue — RESOLVED

**Status: CONFIRMED / CLOSED**

This issue must **not** be listed as unresolved again.

Relevant coordinates / observations:

- `CDS_0080`: terminase small subunit, approximately **40,462–41,064**
- `CDS_0081`: genome-end ORF, approximately **41,064–41,546**
- `CDS_0001`: genome-start ORF, **3–1,154**, positive strand
- Pharokka marks `CDS_0001` as a **partial terminase large subunit**
- Genome end and genome start contain a **55-bp exact overlap**

Interpretation:

- The TerL coding sequence crosses the chosen assembly / linearization boundary.
- `CDS_0001` appearing partial is an **annotation artifact caused by genome boundary representation**, not evidence that the phage genome is incomplete.
- Boundary reconstruction supports a complete TerL ORF.

### Important data-integrity decision

Do **not** manually delete the 55-bp overlap from the original assembly merely to make the annotation visually cleaner.

Current preferred presentation:

- retain the original pipeline-generated genome;
- retain the original annotation / Table 1 / genome map;
- explain the boundary-spanning TerL in the manuscript;
- show boundary reconstruction as supplementary evidence if needed.

This issue is considered scientifically resolved unless new raw-read evidence contradicts it.

---

# 4. Host taxonomic status

**Status: CONFIRMED at genus level; species-level assignment is not justified**

Use:

> **Pseudoalteromonas sp. OB-PA-H**

Do **not** use:

> *Pseudoalteromonas spongiae* OB-PA-H

Reason:

The available host 16S sequence is partial (~400 bp). In the comparable ~382-bp region, multiple reference strains are essentially tied (~99.738% identity), including:

- *P. spongiae* UST010723-006
- *P. piratica* OCN003
- *Pseudoalteromonas* sp. P1-9
- *P. spongiae* SAO4-4
- *P. spongiae* S3655
- **Pseudoalteromonas sp. MMG024**
- other closely related isolates

Therefore:

- UST010723-006 is **not** the unique closest strain.
- Partial 16S does not resolve these strains/species reliably.

Preferred phylogenetic interpretation:

> OB-PA-H belongs to a Pseudoalteromonas lineage closely related to the *P. spongiae–P. piratica* group.

---

# 5. MMG024 — important host-defense comparator

Correct name:

> **Pseudoalteromonas sp. MMG024**

Correct assembly:

> **GCF_021654175.1**

Do not write `NG024` or `NG025`.

MMG024 is one of the closest partial-16S relatives of OB-PA-H and is especially important because its restriction-modification evidence is strong.

## DefenseFinder

- Detects a **Type II RM system**

## RMSFinder

- Supports a complete Type II MTase–REase pairing at the same genomic locus
- Predicted recognition motif: **`GTCGAC`**
- MTase: `NZ_JAKFZO010000023.1_45`
- REase: `NZ_JAKFZO010000023.1_43`

Interpretation:

> MMG024 is a strong, motif-resolved **computational comparator** for Type II RM within the closest available Pseudoalteromonas genomic relatives.

Do not imply that OB-PA-H itself contains this RM locus.

---

# 6. Pseudoalteromonas defense-system analysis

## Dataset

- 37 reference Pseudoalteromonas genomes with WGS
- OB-PA-H included in phylogenetic/taxonomic comparison but **cannot** undergo genome-level DefenseFinder because its WGS is unavailable

## DefenseFinder result

- **29 / 37** reference genomes contain at least one DefenseFinder `type = RM` system.

This statement means **at least one detected RM system**, not necessarily one complete experimentally validated RM locus per genome.

## Closest-lineage comparison

| Genome | DefenseFinder RM status |
|---|---|
| *P. spongiae* UST010723-006 | no RM detected |
| *P. spongiae* SAO4-4 | no RM detected |
| *Pseudoalteromonas* sp. P1-9 | no RM detected |
| *P. spongiae* S3655 | Type I ×2 |
| *P. piratica* OCN003 | Type I |
| **Pseudoalteromonas sp. MMG024** | **Type II** |

Scientific interpretation:

> Closely related Pseudoalteromonas genomes can carry substantially different restriction-modification repertoires despite near-identical partial 16S sequences.

---

# 7. Broader antiviral defenses in close relatives

The host-defense story is broader than RM alone.

Examples among close RM-negative relatives:

## UST010723-006

Detected defense systems include:

- Dpd
- CRISPR-Cas I-F
- dGTPase
- RADAR II

## SAO4-4

Detected systems include:

- CRISPR-Cas I-F
- SspBCDE
- Lamassu
- Shedu

## P1-9

Detected systems include:

- Detocs
- Lamassu
- AbiE
- CBASS

Preferred interpretation:

> Closely related Pseudoalteromonas strains differ in both RM systems and alternative antiviral defense repertoires.

---

# 8. RMSFinder interpretation rules

## Motif-resolved Type II RM examples

Current key examples:

| Genome | Predicted motif |
|---|---|
| *Pseudoalteromonas* sp. Bsw20308 | `AGTACT` |
| *P. ruthenica* CP76 | `CCGCGG` |
| **Pseudoalteromonas sp. MMG024** | **`GTCGAC`** |

These are **predicted recognition motifs**, not experimentally determined methylomes.

## Type IIG

Current RMSFinder Type IIG screen:

- 19 hits
- 16 genomes
- only **4** are labeled `putative`
- the others are nonputative REBASE-like homolog hits and must not all be counted as genuine Type IIG RM systems

Putative examples:

- *P. distincta* ANT/505 → `CGANNNNNNTCA`
- *P. ruthenica* CP76 → `GCGGAG`
- *P. lipolytica* HJ51 → `CTGAAG`
- *Pseudoalteromonas* sp. MMG010 → `GAGGAG`

HJ51 is currently the strongest Type IIG example:

- alignment ~991 / 995 aa
- identity ~61.857%
- E-value 0.0
- DefenseFinder also classifies the same locus (`NZ_CP032090.1_438`) as Type IIG

Do not convert weak/nonputative hits into confirmed systems in scripts, tables, or manuscript text.

---

# 9. Phage H DNA-modification-associated locus

Key region:

> approximately **30.3–33.1 kb**

Important genes:

## `TBDUMFJN_CDS_0054`

- coordinates: approximately **30,363–30,983**
- length: **206 aa**
- annotation: **putative Mom-like DNA modification protein**

## CDS_0058

- coordinates: approximately **32,605–33,063**
- annotation: **DNA methyltransferase**

## CDS_0059

- coordinates: approximately **33,114–33,749**
- annotation: **endonuclease**

A tetranucleotide/compositional analysis was also performed, with a local compositional change overlapping the DNA-modification-associated region.

Use cautious language: this region is **associated with putative DNA-modification functions**; functional biochemical activity has not been directly demonstrated.

---

# 10. Yoshida-sensei requested HHpred → AlphaFold → structure comparison

This workflow is **COMPLETED**.

Target protein:

> **`TBDUMFJN_CDS_0054`, 206 aa**

## HHpred requirements

Use MPI HHpred with default settings and inspect:

- PDB_mmCIF70
- Pfam-A
- NCBI Conserved Domains
- PHROGs

Retain:

- hit list
- sequence alignment
- `.hhr` raw result

Report relevant fields:

- probability
- E-value
- score
- SS
- aligned columns / alignment length
- query coverage
- target length

Key Mom-related hits:

### PF25680.2 — Mom protein family

- probability: **100%**
- E-value: **1.7 × 10⁻38**

### bacteriophage Mu Mom — PDB `8BV8_A`

- probability: **100%**
- E-value: **2.5 × 10⁻37**

### PHROG_1384 — Mom-like DNA modification protein

- probability: **100%**
- E-value: **2.8 × 10⁻36**

Interpretation:

> CDS_0054 Mom-family assignment is supported by annotation plus remote sequence homology plus homology to an experimentally solved Mu Mom structure.

## AlphaFold

Yoshida-sensei's requested setup:

- AlphaFold Server / AlphaFold 3
- **monomer only**
- one 206-aa protein chain
- no DNA
- no RNA
- no ligand
- no additional protein

Inspect and preserve:

- pTM
- pLDDT
- PAE
- raw AlphaFold ZIP
- predicted structure
- confidence files
- relevant screenshots

Current result:

- **pTM = 0.89**

## Structural comparison to Mu Mom

Reference:

> bacteriophage Mu Mom, PDB **8BV8 chain A**

Tool / method:

- RCSB Pairwise Structure Alignment / TM-align

Current comparison:

- **TM-score = 0.72**
- **RMSD = 3.48 Å**
- **aligned residues = 155**
- **sequence identity ≈ 26%**

Interpretation:

> Despite relatively low primary-sequence identity, CDS_0054 shows substantial conservation of the Mom-family fold.

Planned manuscript presentation:

- **Fig. 2c:** AlphaFold-predicted CDS_0054 structure colored by pLDDT
- **Fig. 2d:** CDS_0054 vs Mu Mom `8BV8_A` structural superposition

Do not downgrade this workflow to `TODO`; it is complete.

---

# 11. Comparative genomics status

## ViPTree — COMPLETED

Query:

- `vB_PspS_OBPAh1`

Reference context:

- ~1,647 prokaryotic dsDNA viral references in the analysis

Cultivated/reference phages with ViPTree SG > 0.05 retained for comparison:

- **Vibrio phage VBM1**
- **Pseudoalteromonas phage HS1**
- **Pseudoalteromonas phage HS5**

VBM1 is closest in the proteomic tree among these, but Phage H remains on a distinct branch.

Important:

> ViPTree SG values are **not** the same as VIRIDIC/intergenomic nucleotide-similarity percentages.

## RefSeq local BLAST — COMPLETED

Search types used:

- BLASTn
- discontiguous megablast
- tBLASTx

Whole-genome nucleotide candidate criteria used:

- qcovs ≥ 50%
- nucleotide identity ≥ 70%
- stringent E-value threshold

Result:

> No RefSeq phage met the whole-genome nucleotide-similarity threshold.

HS1 / HS5 show only limited local nucleotide similarity.

VBM1 showed broader translated-protein similarity by tBLASTx (~31% of the Phage H genome in the project analysis), consistent with ViPTree placing it relatively close proteomically.

## IMG/VR marine screening — COMPLETED

Phage H protein set:

- **81 predicted proteins**

Database:

- IMG/VR v6.1 high-confidence marine viral proteins

DIAMOND screening result:

> No single UViG shared homologs with ≥30% of Phage H proteins under the primary screening criteria.

This supports high genomic divergence.

A relaxed candidate-selection framework (e.g. H20 / UViG40) was subsequently used for deeper comparative analysis.

---

# 12. Fourteen-genome comparative set

Current comparison set:

- Phage H
- 3 cultivated/reference relatives
- 10 IMG/VR UViGs

Total:

> **14 genomes**

Analyses performed / incorporated into the comparative framework include:

- standardized Pharokka annotation
- VIRIDIC
- OrthoFinder / protein orthogroups
- protein-content clustering
- MCP phylogeny
- vConTACT2
- targeted five-gene homology analysis

## VIRIDIC/intergenomic similarity examples

Examples of similarity to Phage H:

- `IMGVR_UViG_3300023310_000004` → **8.288%**
- `IMGVR_UViG_3300006920_000414` → **7.836%**
- `IMGVR_UViG_3300022695_000002` → **6.235%**
- `IMGVR_UViG_3300022178_002519` → **5.230%**
- `IMGVR_UViG_3300025543_000265` → **5.209%**
- `Pseudoalteromonas_phage_HS1` → **5.206%**
- `Pseudoalteromonas_phage_HS5` → **5.169%**

These percentages are nucleotide intergenomic-similarity outputs and must never be labeled as ViPTree SG.

---

# 13. Five-gene comparative analysis

Target genes:

- `CDS_0054` — Mom-like
- `CDS_0058` — DNA methyltransferase
- `CDS_0059` — endonuclease
- `CDS_0001` — terminase large subunit
- `CDS_0007` — major head / capsid protein

Search strategy included cross-genome translated homology (`tblastn` in the project workflow).

Scientific purpose:

> Test whether conserved core structural/packaging genes are more broadly retained while DNA-modification-associated genes show patchier lineage-specific distribution.

Do not treat this analysis alone as proof of horizontal gene transfer; HGT is an interpretation requiring appropriate support.

---

# 14. Figures / manuscript integration

Current working state:

| Item | Status |
|---|---|
| Fig. 1 morphology | **TODO: unify final content** (TEM vs plaque wording/figure version has differed across manuscript drafts) |
| Fig. 2 genome + Mom structural evidence | **largely complete** |
| Fig. 3 ViPTree | **complete** |
| Fig. 4 vConTACT2 + MCP phylogeny | **final assembly / manuscript integration pending** |
| Fig. 5 14-genome VIRIDIC/protein comparison | **final assembly / manuscript integration pending** |
| Host RM/defense table/figure | **analysis complete; manuscript/supplement integration pending** |
| Final supplementary-data organization | **pending** |
| Sequence accession placeholders | **must be checked/finalized before submission** |

### Current high-priority manuscript task

The newest host DefenseFinder/RMSFinder results must be integrated carefully into:

- Methods
- Results
- Discussion
- Supplementary data

Key values to preserve:

- 29/37 reference genomes RM-positive by DefenseFinder
- closest-lineage heterogeneity
- MMG024 Type II RM
- MMG024 predicted `GTCGAC`
- broader non-RM defense diversity

---

# 15. Superseded / incorrect statements — DO NOT REINTRODUCE

The following are old, preliminary, or incorrect statements.

## Host

Incorrect:

> OB-PA-H is *Pseudoalteromonas spongiae*

Use:

> **Pseudoalteromonas sp. OB-PA-H**

Incorrect:

> UST010723-006 is the unique closest host strain.

Use:

> multiple strains are tied/near-tied using the available partial 16S sequence.

## MMG024 name

Incorrect:

- NG024
- NG025

Correct:

> **MMG024**

## Genome annotation

Old preliminary value:

> 69 ORFs

Current baseline:

> **81 CDS**

## RM interpretation

Incorrect:

> all 29/37 genomes have fully validated complete RM loci

Correct:

> DefenseFinder detected at least one `type = RM` system in **29/37** genomes.

Incorrect:

> all RMSFinder IIG hits are confirmed Type IIG systems

Correct:

> only a subset are labeled putative; nonputative hits must remain nonputative/homolog-like.

## Motif interpretation

Incorrect:

> MMG024 experimentally has a `GTCGAC` methylation motif

Correct:

> MMG024 has a **predicted** `GTCGAC` recognition motif based on computational RM/REBASE homology.

## Mom interpretation

Incorrect:

> CDS_0054 has experimentally demonstrated Mom enzymatic activity

Correct:

> CDS_0054 is a **putative Mom-family protein supported by strong sequence and structural homology**.

Incorrect:

> Mom has been demonstrated to protect Phage H against the OB-PA-H RM system

Correct:

> host-defense diversity plus phage DNA-modification genes motivate an evolutionary hypothesis; the mechanism is not experimentally demonstrated.

## CDS_0001

Incorrect:

> CDS_0001 partial / genome-boundary completeness remains unresolved

Correct:

> **resolved** as a boundary-spanning TerL annotation artifact supported by terminal overlap / ORF reconstruction; original assembly is retained.

## Similarity metrics

Incorrect:

> 8.288%, 7.836%, etc. are ViPTree SG

Correct:

> they are intergenomic nucleotide-similarity values from the downstream 14-genome comparison.

---

# 16. HPC / computational environment

The user performs much of the analysis on HPC. Do not assume repository files are the only copy of scripts or data.

## Important newer HPC work directories

- `/user4/kyoto1/gebneo/mmbneo1`
- `/user4/kyoto1/gebneo/mmbneo2`

## Important Phage H / MMB paths seen in workflows

Primary Phage H protein example:

- `/aptmp/mmb3/neo2/Isolations_genome_phage2/04_prodigal_PhageH/protein.faa`

Phage H / related analysis root used in prior scripts:

- `/aptmp/mmb3/neo2/Isolations_genome_phage2/`

Pharokka database:

- `/aptmp/mmb3/neo2/Isolations_genome_phage2/db/pharokka`

Merged comparative dataset example:

- `/aptmp/mmb3/neo2/phage_download_NCBI/phageH_RefSeq_IMGVR_H20_UViG40_merged`

Pharokka split genomes:

- `/aptmp/mmb3/neo2/phage_download_NCBI/phageH_RefSeq_IMGVR_H20_UViG40_merged/01_split_genomes_for_pharokka_shortname`

Pharokka output:

- `/aptmp/mmb3/neo2/phage_download_NCBI/phageH_RefSeq_IMGVR_H20_UViG40_merged/02_pharokka_annotation`

RefSeq annotation directories encountered:

- `/aptmp/mmb3/neo2/phage_download_NCBI/refseq_viral/02_pharokka_annotation_refseq_NR`
- `/aptmp/mmb3/neo2/phage_download_NCBI/refseq_viral/02_pharokka_annotation_refseq_NR_fast`

IMG/VR DIAMOND DB example:

- `/aptmp/mmb3/neo2/phage_download_IMG/IMG_VR_2022-09-20_6.1_marine_diamond_db/IMGVR_6.1_high_confidence_marine_prodigal_proteins`

IMG/VR summary example:

- `/aptmp/mmb3/neo2/phage_download_IMG/H_vs_IMGVR_6.1_marine_diamond/H_vs_IMGVR_marine.shared_ORF_summary.tsv`

These paths are historical/current workflow context. Verify existence before hard-coding them into new scripts.

### PBS / module conventions seen in this project

Examples include:

- `#PBS -q APC`
- `#PBS -l select=1:ncpus=20:mem=64gb`
- `module load diamond/2.1.11`
- `module load micromamba/2.3.0`
- `MAMBA_ROOT_PREFIX=/aptmp/mmb3/conda_env`
- `micromamba activate pharokkaENV`

Do not assume the same queue/resources for every task. Preserve or parameterize them unless the user asks to change them.

---

# 17. Recommended repository organization

A GitHub repository for this project should contain **scripts and lightweight documentation**, not large sequencing data.

Suggested structure:

```text
phage-H/
├── AGENTS.md
├── PROJECT_PHAGE_H.md
├── README.md
├── scripts/
│   ├── annotation/
│   ├── blast/
│   ├── imgvr/
│   ├── defense/
│   ├── phylogeny/
│   ├── comparative_genomics/
│   └── figures/
├── config/
│   ├── paths.example.sh
│   └── software_versions.md
├── metadata/
│   └── samples_or_genomes.tsv
├── docs/
│   ├── analysis_status.md
│   └── manuscript_notes.md
└── .gitignore
```

### Do not upload to GitHub by default

Avoid committing:

- raw FASTQ
- BAM/SAM unless very small and intentionally versioned
- large BLAST/DIAMOND databases
- full IMG/VR / RefSeq downloads
- AlphaFold raw ZIPs if large
- large intermediate annotation databases
- secrets / tokens / credentials
- HPC account-specific authentication files

Prefer storing:

- scripts
- small TSV summaries
- software versions
- analysis metadata
- figure-generation code
- manuscript-supporting small result tables
- documentation

---

# 18. Suggested `AGENTS.md` entry point for Codex

Codex should be given a short repository-level instruction file that points to this context document.

Recommended content:

```markdown
# AGENTS.md

Before working on this repository, read `PROJECT_PHAGE_H.md` in full.

Treat `PROJECT_PHAGE_H.md` as the current scientific and workflow baseline.
Do not reintroduce conclusions listed there as superseded.
Do not modify raw data or original assemblies unless explicitly instructed.
When changing analysis scripts, explain which scientific outputs may change and preserve reproducibility.
```

Keep `AGENTS.md` short. Keep detailed scientific context here in `PROJECT_PHAGE_H.md`.

---

# 19. Current prioritized next actions

1. Integrate the completed host DefenseFinder/RMSFinder results into manuscript Methods/Results/Discussion.
2. Finalize Fig. 4 (vConTACT2 + MCP phylogeny).
3. Finalize Fig. 5 (14-genome VIRIDIC/protein-content comparison).
4. Resolve the final Fig. 1 choice/wording (TEM vs plaque version consistency).
5. Freeze supplementary datasets:
   - genome QC / mapping summary
   - RefSeq / IMG/VR searches
   - VIRIDIC
   - five-gene comparison
   - host 16S
   - DefenseFinder
   - RMSFinder
   - CDS_0001 boundary reconstruction evidence
6. Replace manuscript accession placeholders after accession is finalized.
7. Avoid adding unrelated comparative analyses unless they directly strengthen the current story.

---

# 20. Project completion estimate

The major computational analyses are approximately **85–90% complete**.

The project is no longer in a discovery-of-direction phase. It is in:

> **integration → consistency checking → final figures → supplementary-data freeze → manuscript finalization**

The three strongest current computational contributions are:

1. strong multi-method evidence that Phage H is highly divergent from known cultivated and marine viral genomes;
2. strong HHpred + AlphaFold + experimental-structure support for CDS_0054 as a Mom-family protein;
3. systematic evidence that close Pseudoalteromonas relatives differ substantially in RM and other antiviral-defense repertoires, including MMG024 with a computationally supported Type II RM locus.

---

# 21. Change-control rule

When a new analysis changes any scientific fact in this file:

1. update the relevant section;
2. add the new result with exact source/output path if available;
3. mark the previous statement superseded rather than silently deleting important historical context;
4. update **Last updated**;
5. if a script caused the change, record the script/commit associated with it.

This file should remain the durable bridge between:

- ChatGPT project discussions,
- the HPC analysis environment,
- the GitHub repository,
- and Codex coding sessions.
