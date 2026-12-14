# Data gap analysis: soil microbiome coverage of Kazakhstan in public repositories

**Snapshot date:** 2026-12-14  
**Author:** Sabina Tulegenova, M. Kozybayev North Kazakhstan University  
**ORCID:** 0009-0005-8767-9961  
**License:** CC BY 4.0

---

## 1. Rationale and question

Kazakhstan is the ninth-largest country by land area and a major wheat
exporter. Its steppe and dry-steppe soils underpin regional food production
and are subject to drought and salinization. Microbial resources of these
soils are of applied interest for biofertiliser and drought-mitigation
research.

**Question.** Are there publicly available bacterial amplicon, shotgun or
strain-level resources from steppe and agricultural soils of Kazakhstan,
and specifically from North Kazakhstan Region, suitable for comparative
analysis or as a baseline for primary data collection?

---

## 2. Search strategy

All searches were performed by the author through public web interfaces on
2026-12-14.

### 2.1 Primary queries — NCBI SRA

Interface: https://www.ncbi.nlm.nih.gov/sra, database selector set to SRA.

| # | Query | Count |
|---|---|---|
| Q1 | `("soil metagenome"[Organism] OR steppe[All Fields]) AND Kazakhstan[All Fields]` | 990 |
| Q2 | `"soil metagenome"[Organism] AND Kazakhstan[All Fields]` | 743 |
| Q3 | `"rhizosphere metagenome"[Organism]` | 205,692 |
| Q4 | `"rhizosphere metagenome"[Organism] AND Kazakhstan[All Fields]` | 300 |

### 2.2 Regional context — Eurasian steppe belt

| # | Query | Count |
|---|---|---|
| Q5 | `"soil metagenome"[Organism] AND Mongolia[All Fields]` | 20,450 |
| Q6 | `"soil metagenome"[Organism] AND "Inner Mongolia"[All Fields]` | 13,074 |
| Q7 | `"soil metagenome"[Organism] AND chernozem[All Fields]` | 2,779 |

### 2.3 Denominators

| Term | Count in SRA |
|---|---|
| `"soil metagenome"[Organism]` | 1,645,656 |
| `"rhizosphere metagenome"[Organism]` | 205,692 |
| `Kazakhstan[All Fields]` | 17,754 |
| `steppe[All Fields]` | 20,775 |
| `chernozem[All Fields]` | 3,264 |

### 2.4 Other resources

| Resource | Search | Result |
|---|---|---|
| MGnify | samples filtered by `geo_loc_name = Kazakhstan` | 2 samples |
| ENA | advanced search, data type **Read**, country Kazakhstan | 0 records |
| ENA | advanced search, data type **Sample**, taxon 410658 with subordinate taxa, country Kazakhstan | multiple series retrieved |
| BacDive | advanced search, `Country` contains Kazakhstan, predictions excluded | 18 strains |
| BacDive | total database entries at time of query | 102,187 |

**Note on ENA field indexing.** Geographic attributes in ENA are indexed at
sample level, not read level: an otherwise identical query returns zero
records when run against reads and multiple series when run against
samples. Audits querying read-level records for geography will produce
false negatives. The ENA sample-level export does
not contain samples from PRJNA1436766, PRJNA1415146 or PRJNA1473722,
all registered in 2026, although these are present in SRA. Neither
archive alone provided complete coverage at the time of this snapshot;
cross-archive verification was therefore necessary.

---

## 3. Screening

### 3.1 Query-level exclusion

Q1 (990) against Q2 (743) indicates that the `OR steppe[All Fields]` branch
contributed **247 records that are not soil metagenomes**. The term matches
20,775 SRA records overall, including palaeogenomic studies (steppe mammoth,
steppe bison, Pontic-Caspian steppe aDNA), institutional names and surnames.

Q2 was adopted as the candidate pool.

### 3.2 Resolution to project level

The 743 candidate runs were resolved to BioProject level using the
**Find related data** panel on the SRA result page, yielding **17 distinct
BioProjects**. Each project description was read in full.

### 3.3 Classification

| BioProject | Submitter | Content | Decision |
|---|---|---|---|
| PRJNA1366808 | Lanzhou University | Grassland soil, 16S + ITS, 33 samples, national transect | **Include** |
| PRJNA1333381 | National Laboratory Astana | Biologized crop rotations, steppe zone of N. Kazakhstan (grant AP23487280), 9 shotgun samples | **Include** |
| PRJNA1436766 | National Laboratory Astana | "Soil metagenome sequencing", 48 samples, 306 Gbases | **Include** |
| PRJNA1415146 | National Center for Biotechnology | 20 soil metagenomes, Pavlodar / Akmola / Karaganda regions, May–July 2025 | **Include** |
| PRJNA1473722 | Satbayev University | Caspian dryland soils, 18 samples, 16S V3-V4 (338F/806R) | **Include** |
| PRJNA659159 | University of Tartu | Global soil biodiversity survey (EcolChange), 426 samples worldwide, 2,061 experiments; Kazakh subset ~6 samples | **Include** |
| PRJEB103811 | University of Tartu | GloSED, global soil eukaryome (ITS, 18S-V9) | Exclude — eukaryotes |
| PRJNA1503419 | University of Greifswald | 18S V2 myxomycetes, mountain national parks | Exclude — eukaryotes, montane |
| PRJNA309479 | ARRIAM | Core microbiome of Russian soils | Exclude — not Kazakhstan |
| PRJNA649708 | ARRIAM | Dark-chestnut soil under burial mound (500 BC), Lebedevka | Exclude — archaeological |
| PRJNA786393 | Lomonosov MSU | Kerosene impact, pot experiment, coordinates not collected | Exclude — laboratory incubation |
| PRJEB87402 | University of Greifswald | Hydrocarbon degraders, oil-contaminated soils | Exclude — contamination |
| PRJNA1357667 | IBPM RAS | Sierozems of Daulet Asia landfill | Exclude — landfill |
| PRJNA1453728 | Tianjin Inst. Industrial Biotechnology | Pesticide-treated soils, Almaty region | Exclude — agrochemical treatment |
| PRJNA1518046 | IBPM RAS | Biochar and petroleum amendment | Exclude — amendment experiment |
| PRJNA1525832 | Inst. Plant Biology and Biotechnology | Heavy-metal contaminated soil, Ridder and Pervomaisk | Exclude — industrial contamination |
| PRJNA1508369 | Al-Farabi KazNU | Hot springs and saline lakes (aquatic metagenome) | Exclude — aquatic |

### 3.4 Exclusion criteria

| Criterion | Applied to |
|---|---|
| Target is not bacterial 16S rRNA | PRJEB103811, PRJNA1503419 |
| Environment is not soil | PRJNA1508369 |
| Soil anthropogenically contaminated | PRJEB87402, PRJNA1525832, PRJNA1357667, PRJNA1453728 |
| Experimental amendment or laboratory incubation | PRJNA786393, PRJNA1518046 |
| Palaeoenvironmental reconstruction | PRJNA649708 |
| Geographic origin outside Kazakhstan | PRJNA309479 |

### 3.5 Metadata of included shotgun projects

| | PRJNA1333381 | PRJNA1436766 |
|---|---|---|
| BioSamples | 9 | 48 |
| Library type | shotgun | shotgun |
| Data volume | — | 306 Gbases |
| Coordinates | 51.10 N, 71.26 E | 51.10 N, 71.26 E |
| Depth | *not applicable* | 10 |
| Elevation | *not applicable* | 347 |
| Collection dates | 2024-01-11 … 2024-01-19 | 2025-05-02 … 2025-07-20 |
| Package | MIMS.me.soil.6.0 | MIMS.me.soil.6.0 |

Both resolve to a single coordinate pair in Akmola Region, approximately
430 km south of Petropavl. PRJNA1333381 records nine consecutive single-day
collection dates in January, when soils in northern Kazakhstan are frozen;
these are presumably processing rather than field-sampling dates.

### 3.6 Metadata of PRJNA1366808

Verified for SAMN53325415 and SAMN53325417:

| Field | Value |
|---|---|
| Organism | soil metagenome (taxid 410658) |
| Package | Metagenome or environmental v1.0 |
| isolation source | soil |
| host | not applicable |
| collection date | **missing** |
| latitude and longitude | present, 7 decimal places |
| Submitter | Lanzhou University, Xiao-Qian Yang, 2025-11-20 |

Project totals: 66 SRA experiments across 33 BioSamples (paired 16S and ITS
libraries per sample), 3 Gbases. Sampling spans 43.6–54.3 °N and
69.1–81.3 °E. Northernmost points are 54.347, 53.917 and 53.058 °N, all
near 69.1–69.2 °E, within North Kazakhstan Region.

### 3.7 Metadata quality benchmark: PRJNA1473722

Satbayev University (Kossalbayev B.D.), 18 samples, registered 2026-06-02.
Study: "Soil Bacterial Community Structure and Functional Potential in the
Caspian Drylands of Western Kazakhstan".

| Field | Value |
|---|---|
| Target | 16S rRNA V3-V4, primers 338F/806R |
| Platform | Illumina NextSeq 2000, PE300 |
| Depth | 0-10 cm and 10-20 cm, composited |
| Processing | air-dried, 2 mm sieve, debris removed, 400 g |
| ENVO terms | desert biome, desert area, soil |
| Soil chemistry | pH 8.33–9.0, group means reported |
| Locations | Makat, Beyneu, Isatay Districts (Atyrau, Mangystau) |

This is the most completely annotated Kazakh soil dataset identified. The
authors note that collection_date and samp_collect_device were not
specified in the source article and are reported using NCBI missing-value
terms.

### 3.8 Flow

```
SRA records, Q1                                  990
  └─ excluded: non-soil `steppe` branch         −247
Candidate pool, Q2                               743
  └─ resolved to BioProjects                      17
      ├─ excluded by subject                      11
      └─ included                                  6
```

---

## 4. Strain-level resources

BacDive advanced search, `Country` contains Kazakhstan, predictions
excluded: **18 strains** of 102,187 database entries (0.018%) [6]. All 18
records were subsequently opened individually and their isolation data
recorded.

| ID | Species | Strain numbers | Isolation source | Location |
|---|---|---|---|---|
| 8964 | *Corallococcus coralloides* | Cc c673; DSM 51331 | soil with plant residues | Alma Ata |
| 24467 | *Ensifer meliloti* | AK83; DSM 23913 | root nodules of *Medicago falcata* | North Aral Sea |
| 24469 | *Ensifer meliloti* | AK58; DSM 23808 | root nodules of *Medicago falcata* | North Aral Sea |
| 5461 | *Ferroplasma acidiphilum* ᵀ | Y; DSM 12658, JCM 10970 | pyrite-leaching pilot plant | — |
| 24019 | *Flavobacterium thermophilum* ᵀ | G-21; DSM 19814, VKM 1325, CCM 3496, CCUG 22402, NCTC 11526 | hot spring | near Alma-Ata |
| 1446 | *Geobacillus uzenensis* ᵀ | B-10340, U; DSM 23175, VKM B-2229 | formation waters of the Uzen oil field | Uzen |
| 21918 | *Herpetosiphon* sp. | Hp g275 (no collection number) | soil with plant residues, 1989-07-01 | Alma Ata |
| 6334 | *Kofleria flava* | Pl vt4; DSM 14659 | soil | Alma Ata |
| 176482 | *Micromonospora* sp. | DK 4; DSM 118623 | desert soil | — |
| 139845 | *Paenibacillus apiarius* | SBUG 1947; DSM 28162 | water sample | Lake Balkhash |
| 176993 | *Plantactinospora* sp. | DK31; DSM 116794 | soil | — |
| 169414 | *Prosthecodimorpha staleyi* | Strain 22; DSM 113594 | soil | Almaatinsky region, 43.1524 N 76.5543 E |
| 130715 | *Streptomyces* sp. | A12-2; DSM 30943 | air sample | Baikonur |
| 130716 | *Streptomyces* sp. | A10-2; DSM 30944 | air sample | Baikonur |
| 157891 | *Streptomyces* sp. | A9-2; DSM 30945 | air sample | Baikonur |
| 157892 | *Streptomyces* sp. | A9-3; DSM 30946 | air sample | Baikonur |
| 157893 | *Streptomyces* sp. | A12-1; DSM 30947 | air sample | Baikonur |
| 18034 | *Sulfobacillus thermosulfidooxidans* ᵀ | AT-1 (=1A); DSM 9293, VKM B-1269 | spontaneously heated ore deposit | Nikolaev Cu-Zn-pyrite deposit |

ᵀ type strain (4 of 18, per `is_type_strain` flag)

Distribution by environment: soil (n=6, all from Alma-Ata and Almaty
Region, including one unlocalised desert soil), air samples from Baikonur
(n=5), plant root nodules (n=2), aquatic (n=2: hot spring, Lake Balkhash),
industrial installation (n=1), geological deposit (n=1), pyrite-leaching
plant (n=1).

One strain (*Herpetosiphon* sp. Hp g275) carries no collection number,
indicating it is recorded in BacDive without deposition in a public
culture collection. Three accessions carry VKM numbers; the
*Flavobacterium thermophilum* record lists both "BKM 1325" and
"VKM 1325", which are transliteration variants of the same collection
and are counted once.

Three accessions carry VKM numbers, indicating parallel deposition in the
Russian Collection of Microorganisms. DSM numbers span both historical
(9293, 30943–30947) and recent (113594–118623) ranges [6].

No record documents characterization for plant-growth-promoting traits
(auxin production, phosphate solubilization, ACC deaminase activity,
siderophore production) or for drought or salinity tolerance. No record
lists North Kazakhstan Region as the site of isolation.

---

## 5. Findings

**F1.** Bacterial 16S amplicon data from Kazakh soils exist. PRJNA1366808
provides 33 samples with paired 16S and ITS libraries along a 43.6–54.3 °N
transect, including three points within North Kazakhstan Region. This is a
reconnaissance-scale transect rather than a regional survey: three points
cover an oblast of approximately 98,000 km². Across all six included
projects, approximately 134 soil samples from Kazakhstan are represented in
public sequence repositories.

**F2.** Metadata completeness varies widely. PRJNA1366808 records collection
date as `missing` and omits depth, horizon, soil type and land use;
PRJNA1333381 reports depth and elevation as *not applicable*. By contrast,
PRJNA1473722 documents sampling depth, processing protocol, ENVO terms,
primer pair and soil chemistry, and represents the attainable standard for
the region.

**F3.** Kazakhstan accounts for no more than 300 of 205,692 rhizosphere
metagenome records (≤0.146%). This is an upper bound, since
`[All Fields]` matches submitter affiliation rather than sample geography.

**F4.** MGnify contains 2 samples with `geo_loc_name = Kazakhstan`. The
inspected record (ERS2597380, study MGYS00003139, 43.4039 N 76.8889 E,
collected 2017-07-12) is assigned to biome `root:Engineered:Wastewater`;
environment biome, feature and material fields are all null. No curated
soil microbiome data from Kazakhstan were found.

**F5.** The Eurasian steppe belt is represented at both extremes — Inner
Mongolia 13,074 records, Mongolia 20,450 (of which roughly 64% is the Inner
Mongolian subset), chernozem-associated soils 2,779 — while the central
Kazakh sector is covered by a single reconnaissance transect. The term
`chernozem` shows high specificity: 2,779 of 3,264 total mentions (85%) are
soil metagenomes, in contrast to geographic terms dominated by affiliation
matches.

**F6.** Public strain deposits from Kazakhstan number 18 in BacDive, 0.018%
of database entries. Individual inspection of all 18 records shows six of
soil origin, all from Alma-Ata and Almaty Region. None is characterized for
plant-growth-promoting traits, drought tolerance or salinity tolerance, and
none originates from North Kazakhstan Region.

**F7.** No cultivation-based strain collection with documented phenotypic
characterization from Kazakh steppe soils was identified in any resource
searched. Existing holdings are community-level sequence data; the
cultivable fraction and its functional traits remain uncharacterized.

---

## 6. Scope and limitations

**Resources included.** This audit covers INSDC member archives (NCBI SRA,
ENA), the MGnify curated resource, and the BacDive strain metadata
database. CNCB-NGDC (GSA) was not included as a primary source: faceted
holdings statistics indicate 1,957,281 INSDC-derived against 144,669
NGDC-native entries, i.e. the archive functions predominantly as an INSDC
mirror, and NGDC-exclusive content is unlikely to alter conclusions for a
Kazakhstan-focused audit. Culture collection catalogues other than BacDive
(VKM, ATCC, JCM, CGMCC, GCM/WDCM) were outside scope. The Republican
Collection of Microorganisms (Astana) does not provide a publicly
queryable catalogue.

**Depth of verification.** BioSample attributes were tabulated for five of
six included projects (PRJNA1333381, PRJNA1436766, PRJNA1366808,
PRJNA1415146, PRJNA1473722). For PRJNA659159 the Kazakh subset was
established by BioSample-to-BioProject linkage without attribute-level
tabulation. All 18 BacDive records were inspected individually.

**Boundary of inference.** Deposition in international culture collections
is voluntary and incurs cost. Findings F6 and F7 therefore characterise
public catalogue holdings, not the existence of isolates held in
institutional or national collections.

**Interpretive elements.** Source metadata state country only; assignment
of 51.10 N 71.26 E to Akmola Region and of 54.347 N to North Kazakhstan
Region is geographic interpretation by the author. Regional context counts
(Q5–Q7) are uncurated and subject to the affiliation-matching artefact
demonstrated for Kazakhstan in §3.1; they indicate order of magnitude only
and are not comparable to the curated Kazakh figures.

**Temporal validity.** Five of six included projects were registered
between September 2025 and June 2026. Repository holdings grow
continuously; figures reported here are valid for 2026-12-14 and are
expected to diverge thereafter. This is the rationale for dating the
snapshot and archiving raw exports.

---

## 7. Conclusion

Soil microbiome data from Kazakhstan exist but remain sparse and unevenly
annotated. Approximately 134 samples are distributed across six projects;
the only bacterial amplicon transect covering North Kazakhstan Region
provides three points without collection date, depth or land-use metadata,
while two shotgun projects resolve to a single coordinate pair. Public
strain deposits number 18, of which six are of soil origin, all from the
south of the country, and none carries documented plant-growth-promoting
characterization.

A steppe microbiome resource for North Kazakhstan Region therefore cannot
be assembled by meta-analysis of existing holdings. It requires primary
sampling with documented MIxS-compliant metadata, cultivation, and
phenotypic characterization.

---

## 8. Reproduction

Queries: `queries/queries_20261214.md`  
Raw exports: `data/snapshots/20261214/`

## 9. References

BacDive: Schober I. et al. (2025) *Nucleic Acids Research*,
doi:10.1093/nar/gkae959 [6]
