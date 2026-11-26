# *In Silico* CRISPR-Cas9 Modelling and Predictive Analysis of Dyslexia-Linked Variants in *DCDC2* and *ROBO1*

**Project Type:** Independent Computational Genomics Study  
**Current Status:** Ongoing (Conceptual Framework & Pipeline Design Completed; Computational Execution in Progress)

---

### 1. Background & Objective
Dyslexia is a complex neurodevelopmental condition with a recognized genetic component. This independent computational study investigates the predicted molecular and structural consequences of selected candidate variants in ***DCDC2*** (neuronal migration) and ***ROBO1*** (axon guidance), and evaluates whether their surrounding genomic loci are theoretically suitable for targeted CRISPR-Cas9 genome editing.

> *Disclaimer: This is an exploratory computational study aimed at understanding variant biology and theoretical genome-editing feasibility (PAM availability, off-target profiles, and editing strategy selection). It makes no therapeutic or clinical claims.*

---

### 2. Target Genes & Candidate Variants Under Evaluation

| Gene | Biological Role | Candidate SNP | Current Stage |
| :--- | :--- | :--- | :--- |
| ***DCDC2*** | Neuronal migration | `rs2274305` | Variant annotation & validation |
| ***ROBO1*** | Axon guidance | `rs34515208` | Variant annotation & validation |

---

### 3. Planned 9-Step Computational Pipeline
1. **Variant Identification & Validation:** Verify alleles, genomic coordinates, and canonical transcripts via NCBI dbSNP and Ensembl.
2. **Functional Pathogenicity Prediction:** Assess potential amino acid and protein impacts using SIFT and PolyPhen-2.
3. **Evolutionary Conservation:** Evaluate sequence conservation across orthologs using BLAST and Clustal Omega.
4. **Protein Structural Analysis:** Model wild-type and variant structures using SWISS-MODEL and PyMOL.
5. **CRISPR Guide RNA Design:** Screen candidate sgRNAs, PAM sites, and off-target profiles using CHOPCHOP and CRISPOR.
6. **Editing Strategy Assessment:** Compare theoretical feasibility of HDR, base editing, or prime editing based on nucleotide context.
7. ***In Silico* Construct Modeling:** Design and verify proposed constructs in Benchling / SnapGene.
8. **Comparative Sequence Analysis:** Align reference, variant, and simulated edited sequences.
9. **Interpretation & Manuscript Preparation:** Synthesize findings, methodological limitations, and future experimental directions.

---

### 4. Tools & Databases
* **Genomic Databases:** NCBI dbSNP, Ensembl
* **Prediction & Conservation:** SIFT, PolyPhen-2, BLAST, Clustal Omega
* **Structural Modeling:** SWISS-MODEL, PyMOL
* **CRISPR & Sequence Design:** CHOPCHOP, CRISPOR, Benchling, SnapGene
