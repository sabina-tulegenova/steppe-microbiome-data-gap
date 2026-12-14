# ENA sample-level search — series breakdown

Source: ENA Portal, data type Sample, taxon 410658 with subordinate
taxa, country Kazakhstan, no result limit. Retrieved 2026-12-14.

Accession ranges grouped by project after cross-referencing BioSample
records.

| Accession range | n (approx) | Project | Location | Content |
|---|---|---|---|---|
| SAMN53325404–436 | 33 | PRJNA1366808 | 43.6–54.3 °N transect | 16S + ITS, grassland soil |
| SAMN24294541–720 | ~180 | PRJNA786393 | Kyzylorda, lab-incubated | kerosene pot experiment, no coordinates |
| SAMEA117851240–275 | ~36 | PRJEB87402 | 43.443, 52.782 | 16S, oil-contaminated |
| SAMEA117851338–373 | ~36 | PRJEB87402 | 43.443, 52.782 | 18S, oil-contaminated |
| SAMEA120608788–805 | 18 | PRJEB103811 | southern Kazakhstan | GloSED, soil eukaryome |
| SAMN15677712–746 | ~35 | PRJNA649708 | Lebedevka, 50.129/54.028 | dark-chestnut soil under burial mound |
| SAMN62231879–896 | 18 | PRJNA1508369 | Almaty, Zhetysu, Abay, E. Kazakhstan | aquatic metagenome |
| SAMN51794776–784 | 9 | PRJNA1333381 | 51.10, 71.26 | shotgun, Akmola |
| SAMN63021944–951 | 8 | PRJNA1525832 | Ridder, Pervomaisk | heavy-metal contaminated |
| SAMN15921204–579 | 6 | PRJNA659159 | Uralsk, Alatau, Taukum desert | Tartu global survey |
| SAMN53087978–980 | 3 | — | Kyzylorda, 46.081/65.542 | unassigned |
| SAMN04417404–411 | 3 | — | "Eest-Kazakhstan region" | unassigned |

## Notes

The Portal API returns duplicate accession rows as an artefact of
pagination; deduplicate by `sample_accession` before counting.

Two small series (SAMN53087978–980, SAMN04417404–411) were not
assigned to a project during this audit.

Northernmost records in the entire result set are SAMN53325417
(54.347 °N), SAMN53325418 (53.917 °N) and SAMN53325419 (53.058 °N),
all from PRJNA1366808 and all within North Kazakhstan Region.
