# Build status

Generated from:

- BSData `wh40k-10e` commit `97dfd335f63f712aaaf16591f365f3ccf5a0c6f8`
- Official Munitorum Field Manual pages retrieved 20 June 2026
- Official English Faction Packs dated 8–11 June 2026

Applied:

- 1,404 faction/unit point mappings, including chapter-specific Space Marine overrides
- Unit-size and first/second/third-copy conditional pricing
- MFM wargear surcharges where matching 10e options exist
- 339 faction/detachment records with Detachment Points and Force Dispositions
- 1,185 enhancement point records
- 125 detachment-rule text blocks extracted from Faction Packs
- 75 detachment selections not present in the 10e baseline

Known gaps:

- 29 MFM units have no exact 10e data entry and remain listed in
  `../outputs/wh40k-11e-build/mfm-application-report.json`.
- Datasheets and rules not explicitly replaced by a Faction Pack still use the
  10e snapshot and should be treated as provisional.
- Faction Pack extraction is automated. Complex page layouts should be reviewed
  against the source PDFs before competitive use.
- The official app’s complete army-mustering validation is not available in the
  downloadable Core Rules. The dataset exposes Detachment Points but retains
  the 10e detachment-selection constraint until that rule can be verified.
