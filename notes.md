# Project Notes

## Paper 1
**Citation:** Sora et al. 2021, "Extraintestinal Pathogenic *Escherichia coli*: Virulence Factors and Antibiotic Resistance", Pathogens 10:1355

**Link:** https://pmc.ncbi.nlm.nih.gov/articles/PMC8618662/

**Main point:** *E. coli* is mostly commensal, but some strains are pathogenic and fall into pathotypes, either intestinal (IPEC) or extraintestinal (ExPEC). This review focuses on ExPEC, which cause infections like UTIs and sepsis, describes the virulence factors they use, and notes their growing antibiotic resistance.

**Useful for my Project:** Useful because it groups serum resistance genes (traT, iss, CoIV) and says some iron-uptake genes are on CoIV plasmids.

**Genes mentioned (name | function | plasmid or chromosome?):**

| Gene | Category | Function | Located on | ExPEC groups | Source | To check |
|------|----------|----------------------|------------|--------------|--------|----------|
| *traT* | Serum resistance | Inhibition of the classical pathway of complement activity | Plasmid (part of the *tra* operon of the conjugative F plasmid). Also scored as a ColV-like plasmid virulence locus: >84% in clusters 3 and 6, 81% in cluster 4, 19% in cluster 5. | NMEC, SEPEC, APEC | Sora et al. 2021, Table 1 and section 5.4.1; Lian et al. 2025, Results | Why is it so rare in cluster 5? |
| *iss* | Serum resistance | The protection factor against phagocytosis | Both: ColV-like plasmids and chromosomal genomic islands (Lian et al. 2025). Not stated in Sora et al. 2021. | NMEC, SEPEC, APEC | Sora et al. 2021, Table 1; Lian et al. 2025, Introduction and Results | Does the plasmid copy differ from the chromosomal one? |
| *colV*, *cvaC* (*cvaABC*, *cvi*) | Serum resistance (listed in this category in Sora et al. 2021) | Factor facilitating colonisation | Plasmid: markers of ColV plasmids | NMEC, SEPEC, APEC | Sora et al. 2021, Table 1; Lian et al. 2025, Introduction | The two papers disagree: Sora et al. says it helps colonisation, Lian et al. says ColV production does not contribute to virulence. |
| *iuc* (*iucABCD*, *iutA*), *aer* | Iron uptake (aerobactin) | Siderophore, acquisition of Fe2+ / 3+ in the host system | Both: Plasmid (ColV and ColBM plasmids) and chromosomal genomic islands | UPEC, APEC | Sora et al. 2021, Table 1 and section 5.3.3; Lian et al. 2025, Introduction | Are *iuc* and *aer* the same system? Lian et al. uses *iuc*/*iutA* only. |
| *iroN* (*iroBCDEN*) | Iron uptake (salmochelin) | Siderophore receptor, use of Fe ions obtained from the body host | Both: Plasmid (ColV and ColBM plasmids) and chromosomal islands. Four intact chromosomal operons were 99.97% similar to a plasmid one, suggesting whole-operon swaps. | UPEC, NMEC, SEPEC, APEC | Sora et al. 2021, Table 1 and section 5.3.2; Lian et al. 2025, Results | How do I tell plasmid copies from chromosomal copies in my data? |
| *sitABCD* | Iron and manganese uptake | Transportation of Fe, Mn | Both: ColV-like plasmids and chromosomal genomic islands. Four hybrid plasmid/chromosome versions found. | UPEC, APEC | Sora et al. 2021, Table 1; Lian et al. 2025, Introduction and Results | Do hybrid versions affect how I count hits? |
| *kpsMII* (and *kpsMI-neuA*) | Serum resistance (capsule) | The protection factor against phagocytosis and the spreading factor | Not stated | NMEC, SEPEC | Sora et al. 2021, Table 1 and section 5.4.3; | Plasmid or chromosome? |
| *ompA* | Serum resistance (outer membrane protein) | Enable intracellular survival, evasion from the body's defence | Not stated | UPEC, NMEC | Sora et al. 2021, Table 1 and section 5.4.2 | Plasmid or chromosome? Not the same as *ompT*. |
| *shiF* | Iron uptake (aerobactin helper) | Helps with aerobactin secretion. | Both: ColV-like plasmids and chromosomal genomic islands | Not in Table 1 | Lian et al. 2025, Introduction | |
| *hlyF* | Outer membrane vesicles | Increases the production of outer membrane vesicles. | ColV-like plasmid cargo. Chromosome not stated. | Not in Table 1 | Lian et al. 2025, Introduction | Is it also on the chromosome? |
| *etsABC* | Transporter | An ABC transporter. | ColV-like plasmid cargo. Chromosome not stated. | Not in Table 1 | Lian et al. 2025, Introduction | What does it transport? |
| *ompTp* (plasmid copy of *ompT*) | Resistance to host peptides | Plasmid-encoded protease that helped one ExPEC strain resist the human peptide LL-37. | Plasmid copy. Chromosomal copies (*ompT1*, *ompT2*) also exist. | Not in Table 1 | Lian et al. 2025, Results | How do I separate plasmid from chromosomal *ompT* hits? |

**Terms I had to look up:**
- **Bacteria and classification:** Commensal, Peritrichous flagella, Serogroup, Serotype, Pathotype, IPEC, ExPEC, UPEC, NMEC, SEPEC, APEC, MPEC, EPEC, EHEC, ETEC, EAEC, DAEC, EIEC
- **Virulence Factors:** Virulence Factor, Siderophore, Biofilm
- **Host defence and evasion:** Complement, Membrane attack complex, Serum resistance 
- **Genetics and Plasmids:** Conjugative plasmid, ColV plasmid, Pathogenicity island, Horizontal gene transfer 
- **Diseases:** Urinary Tract Infection (UTI), Pyelonephritis, Prostatitis, Biliary infection, Peritonitis, Bacteremia, Sepsis, Hemorrhagic colitis, Hemolytic uremic syndrome, Mastitis, Pyometra
- **Antimicrobial resistance:** AMR, One Health

(Definitions in glossary.md)

**Methods worth borrowing:** 
None, as this is a narrative review with no analysis methods of its own. Table 1 is credited to Sarowska et al. 2019 (Gut Pathogens), so that paper is worth checking as the original source for the gene list.

**Questions / things I'm unsure about:**
- How are ExPEC strains told apart from commensal strains, given that ExPEC also lives harmlessly in the gut? The paper calls ExPEC a "necessary but not sufficient" cause of infection, so what else is needed?
- Which genes in my table are on plasmids and which are on the chromosome? The paper does not say for iss, colV/cvaC, kpsM or ompA. (To answer with paper 2.)
- Are iuc and aer the same aerobactin system under two names?
- iroN can be on ColV/ColBM plasmids or on pathogenicity islands. How do I tell which one I'm looking at in my data?
- Table 1 lists which ExPEC group each gene is found in, but not how common the gene is. How often do commensal strains carry these genes? (This matters for my hypothesis.)
- The paper puts colV/cvaC under serum resistance but only says it helps colonisation. Does it actually contribute to virulence, or does it just mark ColV plasmids?

## Paper 2
**Citation:** Lian et al. 2025, "Convergence of plasmid-driven virulence and antibiotic resistance in *Escherichia coli*", Nature Communications, DOI: 10.1038/s41467-025-67202-9

**Link:** https://doi.org/10.1038/s41467-025-67202-9

**Main point:** This paper studies ColV-like plasmids, which ExPEC strains carry, and how virulence and antibiotic resistance genes end up on the same plasmid. The authors grouped 233 of these plasmids by gene content, and found that virulence cargo genes can move between plasmid and chromosome by recombination, while fusion with other plasmids gives some of them many extra resistance genes, which makes infections harder to treat.

**Useful for my Project:** 
- Lists the cargo genes carried on ColV-like plasmids, which feed my gene shortlist
- Shows how to build a plasmid dataset: PLSDB and RefSeq, completely sequenced, non-redundant
- Gives gene detection cutoffs I can start from (BLASTn, 90% identity, 95% alignment length)
- Warns that most of these virulence genes also exist on the chromosome, which is a limitation for a plasmid-only analysis
- Warns that source metadata is incomplete (only 143 of 233 plasmids had it)

**Genes mentioned:** See the gene table under Paper 1 (updated with this paper). 
New rows added: shiF, hlyF, etsABC, ompTp.

**Terms I had to look up:**
- **Bacteria and classification:** Sequence Type (ST)
- **Virulence Factors:** Colicin, Immunity proteins, Cargo gene
- **Host defence and evasion:** Cathelicidin and LL-37
- **Genetics and Plasmids:** ColV-like plasmid (ColVLP), Replicon and Replicon type, Incompatibility (Inc) group and IncF, Plasmid taxonomic unit (PTU), Co-integrate plasmid, Insertion sequence (IS26), Transposon, Integron, Mobile genetic element, Genomic island, Operon
- **Antimicrobial resistance:** Colistin, mcr-1
- **Bioinformatics tools and methods:** BLASTn, percent identity and alignment length, PlasmidFinder, PLSDB, ABRicate, Non-redundant dataset, ORF, Binary clustering, Manhattan distance, total within sum of squares, Cladogram

(Definitions in glossary.md)

**Methods worth borrowing:**
- Data: PLSDB and NCBI RefSeq plasmids; keep only completely sequenced ones, remove incomplete ones with ambiguous nucleotides, and keep a non-redundant set
- Gene detection: BLASTn at 90% identity and 95% alignment length; an operon counts as present only if all its genes are found
- Defining ColV-like plasmids: more than one gene from at least four of six gene sets (Liu et al. 2018)
- ABRicate v0.8.10 was used for PlasmidFinder replicons and ARG-ANNOT resistance genes (100% query length), not for virulence genes
- Statistics: unpaired two-tailed t-test for resistance gene counts (I plan to compare with Mann-Whitney)
 
**Questions / things I'm unsure about:**
- ColV-like plasmids are defined by their virulence genes. How do I avoid circular reasoning when comparing groups?
- Where do I get enough commensal-source plasmids, given the bias in these databases?
- How should I handle chromosomal copies of the same genes in my limitations?
- What identity and coverage cutoffs should I use, and how do I justify them?
- What do clusters 3 and 6 (ColV) have that clusters 4 and 5 (ColM) lack?
 












  