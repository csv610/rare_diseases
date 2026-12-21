# A Guide to Rare Diseases

An A–Z educational guide based on the Eva Luise und Horst Köhler Foundation (ELHKS) List of Rare Diseases. The project organizes entries from that list into individual LaTeX chapters and maintains a companion CSV inventory for editorial and identifier tracking.

## Project contents

- [`rare_diseases.tex`](rare_diseases.tex) — LaTeX book source, including the title page, scope note, contents, chapter order, and source note.
- [`chapters/`](chapters/) — individual disease and condition entries, included by the main document.
- [`rare_disease_master_inventory.csv`](rare_disease_master_inventory.csv) — inventory with chapter slug, current chapter status, canonical name, synonyms, identifiers, prevalence fields, source URL, and verification status.

## Build the book

Install a LaTeX distribution that includes the packages used by the document (`geometry`, `hyperref`, and `lmodern`), such as TeX Live or MiKTeX. From the repository root, run LaTeX twice to resolve the table of contents and cross-references:

```sh
pdflatex rare_diseases.tex
pdflatex rare_diseases.tex
```

The resulting PDF is `rare_diseases.pdf`. Build output files are generated in the repository root by default.

## Editorial scope and medical use

The guide follows the coverage and naming of the ELHKS list, which describes itself as a limited selection among thousands of rare diseases. Some source entries are broad groups, related conditions, or terms that may not themselves denote a disease. Confirmed duplicates and synonymous names are consolidated, while clinically distinct subtypes are retained.

Entries are being developed as general educational reviews. Clinical and bibliographic verification is pending, as reflected in the inventory. Information may be incomplete or change as evidence and clinical practice evolve. This project is not a clinical reference and does not provide medical advice; an entry cannot establish or exclude a diagnosis. Readers should consult qualified health professionals and current disease-specific references.

## Source

[Eva Luise und Horst Köhler Foundation — List of Rare Diseases](https://elhks.de/en/rare-diseases/list-rare-diseases/). The source page is cited in the book as accessed 19 December 2026.
