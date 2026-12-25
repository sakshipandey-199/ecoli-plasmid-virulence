# Group definitions

Database: PLSDB 2024 version (data version 2024_05_31_v2), accessed December 2026.

## Pathogenic-source
- The record states an infection outside the gut (for example urinary tract infection, cystitis, meningitis, bloodstream infection or sepsis, or another focal infection).

## Commensal-source
- The record explicitly states a healthy host (for example "healthy human", "healthy college student").
- The strain is not an intestinal pathotype.

## Unclear (excluded from analysis)
- Host, source or disease fields are missing, or "disease: none" with no statement that the host was healthy.

## Excluded
- Intestinal pathotypes (EHEC, STEC, ETEC, EPEC) and records with diarrhoea, gastroenteritis or HUS (assumed to be STEC-associated).

## Open decisions
- Minimum plasmid size: 20 kb.
- Animal hosts are excluded.
- At most 5 plasmids per BioProject, chosen at random (seed 1). If a record lists several BioProjects, use the first one listed.

## Why these are proxies
The source of an isolate is not proof of pathogenicity. ExPEC can live harmlessly in the gut, and metadata in BioSample is often incomplete.
