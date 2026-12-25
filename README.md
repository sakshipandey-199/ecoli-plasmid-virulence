# ecoli-plasmid-virulence
Comparing virulence and serum-resistance genes on plasmids from pathogenic vs commensal *E. coli*

**Question:** Do plasmids from pathogenic *E.coli* isolates carry more serum-resistance/virulence genes than plasmids from non-pathogenic strains?

**Hypothesis:** Plasmids from clinical (extraintestinal) isolates will carry more virulence genes per kb, and more often carry serum-resistance genes, than plasmids from commensal isolates.

**What counts as a result:** A comparison of gene counts and gene presence between the two groups, with effect sizes and honest limitations. A null result is still a valid outcome.

## Plan

**Group definitions (proxy, full rules in group_definitions.md):**
- Pathogenic-source plasmids: from *E. coli* isolates with a stated infection outside the gut (for example urinary tract infection, meningitis, bloodstream infection or sepsis).
- Commensal-source plasmids: from isolates where the host is explicitly stated to be healthy, and the strain is not an intestinal pathotype.
- Records with missing or vague metadata are labelled unclear and left out. Intestinal pathotypes (EHEC, STEC, ETEC, EPEC), diarrhoea, gastroenteritis and HUS are excluded.
- These labels are a proxy. The source of an isolate is not a confirmed measure of pathogenicity, and the two groups overlap genetically.

**Sample size:** about 20 plasmids per group to test the pipeline, then scale up if the metadata allows. A pilot of 25 records is in data/plasmid_metadata_pilot.csv.

**Data source:** PLSDB, 2024 version (data version 2024_05_31_v2). Keep only complete, non-redundant plasmids. PLSDB removes identical sequences only, so near-identical plasmids from the same study or strain will be checked and reduced by hand, using BioSample and BioProject IDs.

**Genes of interest:**
- Core: *traT*, *iss*, *cvaC*, *iucABCD*/*iutA*, *iroBCDEN*, *sitABCD*
- Extra: *shiF*, *hlyF*, *etsABC*, *ompTp*
- Chromosome-associated genes (*kpsMII*, *ompA*) are tracked as background only.

**Detection method:** BLASTn (or ABRicate with a virulence database), starting from 90% identity and 95% alignment length, as used by Lian et al. 2025. An operon counts as present only if all its genes are found. Final cutoffs and the reasons for them will be recorded here.

**Analysis:**
- Per plasmid: number of virulence genes, whether it carries any serum-resistance gene, and genes per kb (to adjust for plasmid size).
- Compare groups with Mann-Whitney U (counts and genes per kb) and Fisher's exact test (presence or absence), and report medians and effect sizes, not only p-values.
- Apply Benjamini-Hochberg correction if testing many individual genes.
- Repeat the analysis with and without very small plasmids (decision on minimum size pending).

**Tools:** Python (Biopython, Pandas, Matplotlib, SciPy) in Google Colab.

**Known limitations:**
- Group labels are a proxy based on source metadata, and many records have incomplete metadata.
- Confirmed healthy-host records are a small fraction of the records checked so far.
- Databases are biased towards clinical and antibiotic-resistant isolates.
- Records from the same study may not be independent.
- The same virulence genes also occur on the chromosome, which a plasmid-only analysis cannot see.
- Gene presence does not prove function or expression.
- Results depend on the identity and coverage cutoffs chosen.

**Timeline (target):**
- Phase 1, define groups and label records: through the week of 21 Dec
- Phase 2-3, download plasmids and detect genes: week of 28 Dec
- Phase 4-5, analysis and plots: week of 4 Jan
- Phase 6, write-up and cleanup: week of 11 Jan

## Data Filtering

| Step | Pathogenic-source | Commensal-source | Total |
|------|-------------------|------------------|-------|
| All PLSDB entries | | | 72,556 |
| Escherichia coli | | | 14,262 |
| Human host, length over 20 kb | | | (number) |
| Labelled (excluding unclear and exclude) | (number) | (number) | (number) |
| After one per BioSample | (number) | (number) | (number) |
| After cap of 5 per BioProject | (number) | (number) | (number) |

**File:** plsdb_summary.csv, the full PLSDB table (72,556 entries). It is not uploaded to this repository because of its size. To reproduce, download the full table from the PLSDB Download page (data version 2024_05_31_v2).

## Files

- [notes.md](notes.md): reading notes on the two key papers
- [glossary.md](glossary.md): terms used in the project
- [genes.md](genes.md): gene table merged from both papers
- [group_definitions.md](group_definitions.md): rules for labelling and selecting plasmids
- [data/plasmid_metadata_pilot.csv](data/plasmid_metadata_pilot.csv): hand-labelled pilot of 25 *E. coli* plasmid records
- data/plasmid_metadata_selected.csv: final plasmids used in the analysis (to be added)
- notebooks/: Colab notebooks for filtering, gene detection and analysis (to be added)
- figures/: plots (to be added)
