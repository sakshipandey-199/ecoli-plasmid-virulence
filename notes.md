# Project Notes

## Paper 1
**Citation:** Sora et al. 2021, "Extraintestinal Pathogenic Escherichia coli: Virulence Factors and Antibiotic Resistance", Pathogens 10:1355

**Link:** https://pmc.ncbi.nlm.nih.gov/articles/PMC8618662/

**Main point:** *E. coli* is mostly commensal, but some strains are pathogenic and fall into pathotypes, either intestinal (IPEC) or extraintestinal (ExPEC). This review focuses on ExPEC, which cause infections like UTIs and sepsis, describes the virulence factors they use, and notes their growing antibiotic resistance.

**Useful for my Project:** Useful because it groups serum resistance genes (traT, iss, CoIV) and says some iron-uptake genes are on CoIV plasmids."

**Genes mentioned (name | function | plasmid or chromosome?):**

| Gene | Category | Function | Located on | ExPEC groups | Source | To check |
|------|----------|----------------------|------------|--------------|--------|----------|
| *traT* | Serum resistance | Inhibition of the classical pathway of complement activity | Plasmid (part of the *tra* operon of the conjugative F plasmid). Also scored as a ColV-like plasmid virulence locus: >84% in clusters 3 and 6, 81% in cluster 4, 19% in cluster 5. | NMEC, SEPEC, APEC | Sora et al. 2021, Table 1 and section 5.4.1; Lian et al. 2025, Results | Why is it so rare in cluster 5? |
| *iss* | Serum resistance | The protection factor against phagocytosis | Both: ColV-like plasmids and chromosomal genomic islands (Lian et al. 2025). Not stated in Sora et al. 2021. | NMEC, SEPEC, APEC | Sora et al. 2021, Table 1; Lian et al. 2025, Introduction and Results | Does the plasmid copy differ from the chromosomal one? |
| *colV*, *cvaC* | Serum resistance (listed in this category) | Factor facilitating colonisation | Not stated in this paper | NMEC, SEPEC, APEC | Sora 2021, Table 1 | Confirm in the ColV paper that these mark ColV plasmids |
| *iuc*, *aer* | Iron uptake | Siderophore, acquisition of Fe2+ / 3+ in the host system | Plasmid (ColV and ColBM plasmids) | UPEC, APEC | Sora 2021, Table 1 and section 5.3.3 | Are *iuc* and *aer* the same system? |
| *iroN* | Iron uptake | Siderophore receptor, use of Fe ions obtained from the body host | Plasmid (ColV and ColBM plasmids) or pathogenicity islands | UPEC, NMEC, SEPEC, APEC | Sora 2021, Table 1 and section 5.3.2 | How do I tell plasmid from island copies in my data? |
| *sitA*, *sitB*, *sitC* | Iron uptake | Transportation of Fe, Mn | Not stated | UPEC, APEC | Sora 2021, Table 1 | Plasmid or chromosome? |
| *kpsMII* (and *kpsMI-neuA*) | Serum resistance (capsule) | The protection factor against phagocytosis and the spreading factor | Not stated | NMEC, SEPEC | Sora 2021, Table 1 and section 5.4.3 | Plasmid or chromosome? |
| *ompA* | Serum resistance (outer membrane protein) | Enable intracellular survival, evasion from the body's defence | Not stated | UPEC, NMEC | Sora 2021, Table 1 and section 5.4.2 | Plasmid or chromosome? |

**Terms I had to look up:**
- **Bacteria and classification:** Commensal, Peritrichous flagella, Serogroup, Serotype, Pathotype, IPEC, ExPEC, UPEC, NMEC, SEPEC, APEC, MPEC, EPEC, EHEC, ETEC, EAEC, DAEC, EIEC
- **Virulence Factors:** Virulence Factor, Siderophore, Biofilm
- **Host defence and evasion:** Complement, Membrane attack complex, Serum resistance 
- **Genetics and Plasmids:** Conjugative plasmid, ColV plasmid, pathogenicity island, horizontal gene transfer 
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
**Citation:** Lian et al. 2025, "Convergence of plasmid-driven virulence and antibiotic resistance in Escherichia coli", Nature Communications, DOI: 10.1038/s41467-025-67202-9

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

  