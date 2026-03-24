# GeneScanner Tutorial

Welcome to the GeneScanner wiki.

This page shows how to run GeneScanner 

All examples use the test dataset in the `test/` folder:

* `icaA_alignment.fa` – aligned nucleotide sequences of the *icaA* gene
* `icaA_groups.csv` – example metadata for grouping
---

1. [Nucleotide and/or Protein Analysis](#1-nucleotide-andor-protein-analysis) 
2. [Grouping Analysis](#2-grouping-analysis) 
3. [Visualisation](#3-visualisation)

---

## 1. Nucleotide and/or Protein Analysis

GeneScanner accepts:

* `-t n` → nucleotide analysis only
* `-t p` → protein analysis only
* `-t both` → translate nucleotide → protein, for both nucleotide and protein

### 1.1 Nucleotide-only or Protein-only run

Use this mode if you already have the correct alignment type (nucleotide or amino acid).
For the tutorial dataset, `icaA_alignment.fa` is **nucleotide**, so we use `-t n`. You need to use `-t p` for protein alignment file.

```bash
GeneScanner -a icaA_alignment.fa -t n -o ./result/
```

The output Excel will contain at least:

* `NucAnalysis`
  Per-position summary table 
* `NucleotideMatrix`
  Matrix of isolate name - mutation type
* `Summary Statistics`

You can prepend a custom prefix to all outputs:

```bash
GeneScanner -a icaA_alignment.fa -t n -o ./result/ --job_id icaA_tutorial
```

Resulting files will be named like:

* `./result/icaA_tutorial_n_mutation_analysis.xlsx`
* `./result/icaA_tutorial_output.log` (run log)

**TODO: screenshot of output excel file**

---

#### Choosing a reference

By default, the first surviving sequence in the alignment is treated as the reference.
To force a specific reference:

```bash
GeneScanner -a icaA_alignment.fa -t n --reference 48100 -o ./result/
```

All mutation calls in `NucAnalysis` are then reported relative to that isolate.

---

#### Change Reading Frame 

For nucleotide analysis, GeneScanner groups sites into codons using the reading frame.

```bash
GeneScanner -a icaA_alignment.fa -t n --frame 3 -o ./result/
```

* `--frame` can be 1, 2, or 3 (default = 1)

---

### 1.2 Protein analysis from a nucleotide alignment

Use this when you start with nucleotide FASTA but you also want protein-level interpretation.

```bash
GeneScanner -a icaA_alignment.fa -t both -o ./result/
```

This will reset the alignment and each ungapped nucleotide sequence will be translated and realigned.
At output Excel file, you now get:

   * `NucAnalysis`, `NucleotideMatrix`
   * `ProtAnalysis`, `ProteinMatrix`
   * `Summary Statistics`

**TODO: paste a screenshot of the `Summary Statistics` sheet showing both tables.**

---

### 1.3 Sequence quality filters

Low-quality or divergent sequences can damage the alignment and inflate apparent “mutation hotspots.”
To limit that, GeneScanner filters sequences before analysis using:

`--min_identity`
  Minimum % identity to the chosen reference (default: 80.0)
* `--min_coverage`
  Minimum % of aligned, non-gap positions compared to the full alignment length (default: 80.0)

Example (stricter filtering):

```bash
GeneScanner -a icaA_alignment.fa -t both --min_identity 90 --min_coverage 90 -o ./result/
```

All removed sequences and their QC metrics are logged in `<job_id>_output.log`. This log is always written, even if you used `--quiet`.

**TODO: include a short snippet from an actual `<job_id>_output.log` showing e.g.:
`Removed ISO123: coverage=52.13% identity=61.77%`**

---

### 1.4 Generating a VCF

If you are running nucleotide analysis (`-t n` or `-t both`), you can also generate a SNP VCF. This employs **snp-sites**.

```bash
GeneScanner -a icaA_alignment.fa -t n --vcf -o ./result/ 
```

### 1.5 Optional Useful Flags

* `--debug`
  Enables debug-level logging and writes more detail into `<job_id>_output.log`.
* `--quiet`
  Suppresses most console output but still logs to the file.
* `--temp`
  Keeps intermediate files (e.g. translated protein FASTA, MAFFT input) instead of deleting them.


---

## 2. Grouping Analysis

Grouping mode lets you analyse different subsets (e.g. phenotype, lineage, clade) in a single run.
Each group gets its own sheets in the Excel file.

### 2.1 Prepare a groups file

Create a CSV with two columns: `Isolate,Category`.

Example (`icaA_groups.csv` provided in `test/`):

```text
Isolate,Category
isoA,Lineage1
isoB,Lineage1
isoC,Lineage2
isoD,Lineage2
```

* `Isolate` must match the FASTA headers exactly (before any QC filtering).
* `Category` is any label you want to use (no spaces recommended, but allowed).
* If an isolate in the CSV is not found in the FASTA (or was filtered out for low identity/coverage), that case is logged and ignored.

### 2.2 Run with grouping

```bash
GeneScanner -a icaA_alignment.fa -t n --groups icaA_groups.csv -o ./result/ --job_id icaA_group
```

What you get in the Excel:

* `NucAnalysis(Lineage1)`
* `NucAnalysis(Lineage2)`
* `NucleotideMatrix(Lineage1)`
* `NucleotideMatrix(Lineage2)`
* `Summary Statistics`

**TODO: add a screenshot of the Excel sheet list (left sidebar in Excel) showing `NucAnalysis(Lineage1)`, `NucAnalysis(Lineage2)`, etc.**

---

### 2.3 Different reference per group (optional)

By default, all groups are compared to the same global reference isolate (either `--reference` or the first sequence).

You can override this and give each group its own reference using `--reference_csv`.
This CSV maps group → reference isolate.

Format:

```text
Isolate,Category
REF_Lineage1,Lineage1
REF_Lineage2,Lineage2
```

Then run:

```bash
GeneScanner -a icaA_alignment.fa -t n --groups icaA_groups.csv --reference_csv group_refs.csv -o ./result/ 
```

---

## 3. Visualisation

GeneScanner offers the default visualisation tool (`GeneScanner-viewer`). This will take the output Excel file from GeneScanner as input and the name of the worksheet within it containing the data for visualisation.

```bash 
GeneScanner-viewer -i ./result/icaA_tutorial_n_mutation_analysis.xlsx -w "NucleotideAnalysis(carrier)"
```

To save the output PNG file, specify an output directory

```bash
GeneScanner-viewer -i ./result/icaA_tutorial_n_mutation_analysis.xlsx -w "NucleotideAnalysis(carrier)" -o ./results/
```

The above command will generate an output like this
<img width="1000" height="500" alt="NucleotideAnalysis(carrier)_nucleotide_analysis" src="https://github.com/user-attachments/assets/16b4a886-e26d-472b-9e1b-82b17b1a15c3" />

