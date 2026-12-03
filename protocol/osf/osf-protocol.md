# Edge Computing in Africa

**A scoping review of the case for local computing: sovereignty, privacy, compliance, latency, resilience and bandwidth**

Scoping review protocol · SALSA framework · OSF Registration, Version 1.0

**Michael Awoniran** · Oyinebiladou Omemu · Taofeeq Mukhtar Akorede · Elias Derby · DBMS Engineering Group

https://dbms.engineering

This protocol fixes, before any search is run, how we will find, select, chart and analyse research on where African data is stored and processed, and what that means for sovereignty, privacy, legal compliance, latency, resilience and bandwidth. **Only studies published in venues ranked Q1 by the SCImago Journal Rank are eligible.**

| Item | Detail |
|---|---|
| Review type | Scoping review |
| Framework | SALSA |
| Reporting | PRISMA ScR |
| Evidence standard | Q1 venues only, SJR |
| Review team | Four reviewers |
| Publication window | 2015 to final search |
| Planned start | 11 November 2026 |
| Planned end | 31 December 2026 |

## 01 Study information

### Title

Edge Computing in Africa: A Scoping Review of Sovereignty, Privacy, Compliance, Latency, Resilience and Bandwidth

### Review team

| Name | Role |
|---|---|
| Michael Awoniran | Lead reviewer and guarantor. Conception, search design, selection, charting, appraisal, synthesis, analysis and writing. |
| Oyinebiladou Omemu | Contributor and reviewer. Selection, charting checks, appraisal, synthesis and review of the manuscript. |
| Taofeeq Mukhtar Akorede | Contributor and reviewer. Selection, charting checks, appraisal, synthesis and review of the manuscript. |
| Elias Derby | Contributor and reviewer. Selection, charting checks, appraisal, synthesis and review of the manuscript. |

All four team members are affiliated with DBMS Engineering Group. Contributions will be reported in the final review using the CRediT taxonomy.

### Institution

DBMS Engineering Group, https://dbms.engineering

### Background

Much of the data generated in Africa is stored and processed outside the continent. Cloud regions, content delivery networks and the data centres behind popular services are still concentrated in Europe, North America and a few African hubs. The public debate about changing this focuses on two arguments. The first is legal: once personal data crosses a border, another country's laws may govern who can access it, even as African states adopt their own data protection regimes, including Nigeria's Data Protection Act 2023 (NDPA), South Africa's Protection of Personal Information Act 2013 (POPIA), Kenya's Data Protection Act 2019 (DPA) and the African Union's Malabo Convention. The second is speed: every request served from another continent adds a long round trip.

Two further arguments are heard less often but may matter more. **Resilience:** services that depend on distant infrastructure fail when submarine cables are cut, as happened along the West African coast in 2024, when backhaul is congested or when grid power fails. **Bandwidth:** international capacity and transit remain scarce and expensive in much of the continent, so every byte that does not need to travel is a saving for operators and users alike.

Edge computing, which places processing and storage close to where data is produced, is proposed as an answer to all six concerns. Yet the evidence on whether it delivers, for which applications, and under what conditions of ownership and design, is scattered across computer science, networking, law and policy, and has never been mapped. This scoping review maps it, and tests a set of propositions stated in advance (section 02).

### Objectives

- Map where African data is physically stored and processed, who owns and controls that infrastructure, and which jurisdictions govern it.
- Identify edge architectures that keep personal data local, and how they decide what may lawfully be exported.
- Describe how African data protection laws translate into design requirements for computing systems.
- Collect measured latency costs of distant infrastructure, and identify which classes of application actually need the edge rather than a regional data centre.
- Map the evidence on how local computing keeps services running through cable, power and cloud failures, and how much backhaul it saves.
- Test six propositions about the case for edge computing in Africa against the evidence, and set out a research agenda and design lessons for builders.

### Review type

A scoping review, chosen because the evidence spans technical, legal and policy research and the aim is to map its extent, nature and gaps rather than to estimate a single effect. The review is organised by the SALSA framework, Search, AppraisaL, Synthesis and Analysis (Grant and Booth, 2009; Booth et al., 2022), follows the scoping review methods of Arksey and O'Malley (2005), Levac et al. (2010) and the JBI (Peters et al., 2020), and is reported to PRISMA ScR (Tricco et al., 2018).

### Current stage

Protocol. No searches have been run and no data collected at the time of registration.

### Dates

Start: 11 November 2026. End: 31 December 2026.

### Funding

To be confirmed. If none, this will read: no specific funding was received.

### Conflicts of interest

To be confirmed. If none, this will read: the authors declare no conflicts of interest.

### Overlapping authorship

If a team member is an author of an eligible study, that study is selected, charted and appraised only by other members of the team.

## 02 Research questions

**RQ1 Sovereignty.** Where does African data physically live, and whose laws govern it once it leaves?

*Charted: storage and processing location, provider, ownership, who holds the keys, orchestration, jurisdictions and transfer routes.*

**RQ2 Privacy.** Can edge architectures keep personal data close to the people it belongs to?

*Charted: architecture, privacy technique, what data stays local, how data is reduced before it travels, privacy outcome.*

**RQ3 Compliance.** How do laws like Nigeria's NDPA, South Africa's POPIA and Kenya's DPA shape system design?

*Charted: laws cited, obligations, design requirements derived, what data is exported and on what legal basis.*

**RQ4 Latency.** What do users pay in round trips when their requests are served from another continent?

*Charted: vantage points, server locations, measured round trip times, application class and its latency need.*

**RQ5 Resilience.** What keeps services running when the cable, the grid or the cloud goes down?

*Charted: failure scenario, offline or degraded operation, recovery, measured availability.*

**RQ6 Bandwidth.** How much scarce and costly backhaul does processing at the edge save?

*Charted: traffic reduced at the edge, backhaul and transit costs, data costs to users, behaviour under load.*

### PCC framing

Following the JBI guidance for scoping reviews, the questions are framed by Population, Concept and Context.

| Element | Definition used in this review |
|---|---|
| Population | Users, organisations, systems and data in African countries |
| Concept | Where data is stored and processed (edge, fog, cloud, data centres, content delivery) and its implications for sovereignty, privacy, legal compliance, latency, resilience and bandwidth |
| Context | Any African country or region; studies published from 2015 in Q1 ranked venues |

### Propositions to test

The team holds a prior position on the case for edge computing in Africa. Rather than leave it implicit, we state it here as six propositions that the review will test. They are not assumed to be true.

| ID | Proposition | RQ |
|---|---|---|
| P1 | Resilience and bandwidth are the strongest arguments for local computing in Africa, and the ones the debate most often leaves out. | 5, 6 |
| P2 | Privacy and export compliance are real gains, provided systems process data locally and export only what the law allows. | 2, 3 |
| P3 | Low latency is decisive for a growing but still narrow class of real time applications; for most others, a regional data centre is enough. | 4 |
| P4 | Sovereignty follows only when the edge is locally owned, locally keyed and openly orchestrated. | 1 |
| P5 | Systems that succeed are edge native from the start: local first, adaptive under load, and denaturing data before it travels. | All |
| P6 | The edge premium is paid only for applications that cannot live without it, and Africa has more of them than most. | All |

**Safeguards.** The propositions play no part in the search or in selection. The charting form records evidence for and against each one, and disconfirming studies are actively sought and reported with equal prominence. Each proposition is judged in section 09.

## 03 Review framework

| Stage | Purpose |
|---|---|
| Search | One validated search string across technical, legal and multidisciplinary databases, plus citation chasing. |
| AppraisaL | Q1 venue gate, two stage selection against the eligibility criteria, and a quality profile of every included study. |
| Synthesis | Charting each study against the six research questions and the propositions, then numerical and thematic summaries. |
| Analysis | Testing the propositions, evidence gap maps, cross theme analysis and lessons for builders. |

### How the stages map

| SALSA stage | Scoping review stage | Section |
|---|---|---|
| Protocol | Identifying the research questions; eligibility | 01, 02, 04, 05 |
| Search | Identifying relevant studies | 06 |
| AppraisaL | Study selection and quality profiling | 07 |
| Synthesis | Charting the data; collating and summarising | 08 |
| Analysis | Reporting results and implications | 09 |
| Reporting | PRISMA ScR, open materials | 10 |

## 04 Evidence standard

> Every included study must be published in a venue ranked Q1 by the SCImago Journal Rank (SJR). Studies in venues ranked Q2, Q3 or Q4, or not ranked at all, are excluded.
>
> The rule applies to every record, however it was found, including through Google Scholar, African Journals Online and citation chasing. There are no exceptions.

### Ranking source

SCImago Journal and Country Rank (SJR), built on Scopus data. SJR is openly accessible, so any reader can repeat every quartile check, and it ranks law and social science journals and conference proceedings series as well as computing journals, which this multidisciplinary question needs.

### Reference year

The quartile is taken for the year the study was published. If SJR has not yet released rankings for that year, the most recent available year is used and this is flagged in the charting record.

### Subject categories

A venue qualifies if it is Q1 in at least one of its SJR subject categories in the reference year. All categories and their quartiles are recorded, so that readers can see which disciplines the evidence comes from.

### Verification

On the day the search is run, the full SJR ranking file is downloaded and archived in the project repository, so that later updates cannot change decisions. Each record is matched to the file by ISSN, and the venue title, ISSN, category, quartile and reference year are recorded. The lead reviewer performs the check and a second team member verifies every decision against the archived file.

### What Q1 does not mean

A Q1 ranking describes the venue, not the individual article. It is an eligibility filter, not a measure of quality, so every included study is also profiled on its own merits (section 07).

### Known consequences

The rule will exclude grey literature, most conference papers, including many network measurement papers, and many journals published on the continent. We treat this as a limitation to measure rather than ignore:

- Records excluded only because of their quartile are counted and tabulated by country, research question and venue type, but are not charted.
- The share of included studies with at least one author affiliated with an African institution is reported.
- The discussion states plainly what a Q1 only evidence base can and cannot show.

## 05 Eligibility criteria

### Definitions

**Computing infrastructure** means the places where data is stored or processed: edge, fog, cloudlet and multiaccess edge computing, cloud regions, data centres, content delivery networks and internet exchange points.

**African context** means that the system is deployed in, the data or measurements come from, the law analysed belongs to, or the design explicitly targets one or more African countries. Author affiliation alone does not count. Multiregion studies qualify if African results are reported separately.

### Inclusion criteria

| ID | A study is included only if all apply |
|---|---|
| IC1 | It concerns computing infrastructure, as defined above |
| IC2 | It addresses at least one of sovereignty, privacy, legal compliance, latency, resilience or bandwidth |
| IC3 | It has an African context, as defined above |
| IC4 | It is an original, peer reviewed study of any design: technical, measurement, empirical, legal or policy analysis |
| IC5 | Its venue is ranked Q1 by SJR in the reference year (section 04) |
| IC6 | It was published from 1 January 2015 to the date of the final search, with full text in English |

### Exclusion criteria

| ID | A study is excluded if any applies |
|---|---|
| EC1 | The venue is ranked Q2, Q3 or Q4, or is not ranked by SJR |
| EC2 | Not an original study: reviews, editorials, opinion, posters, abstracts only, theses, preprints or grey literature. Relevant reviews are used for citation chasing. |
| EC3 | The publication has been retracted |
| EC4 | Duplicate or superseded report of the same study; the most complete version is kept |
| EC5 | Computing infrastructure is mentioned only in passing |
| EC6 | None of the six themes is addressed |
| EC7 | No African context |
| EC8 | Full text unavailable after contacting the authors, or not available in English |

For each excluded record, the first criterion that applies, in the order listed, is recorded as the reason. Retraction status is checked through Crossref and the Retraction Watch database. If a full text cannot be obtained, the corresponding author is emailed once and given two weeks to reply.

## 06 Search

### Information sources

| Source | Role |
|---|---|
| Scopus | Primary database, aligned with SJR rankings |
| Web of Science | Core Collection, primary multidisciplinary database |
| IEEE Xplore | Primary database for computing and networking |
| ACM Digital Library | Full text collection, primary database for computing and networking |
| HeinOnline | Primary database for law journals, for RQ1 and RQ3 |
| ScienceDirect | Primary database |
| Google Scholar | Supplementary, first 200 results by relevance |
| African Journals Online | Supplementary, for regional discovery; the Q1 rule still applies |

Reports from data protection authorities, the African Union, Smart Africa, the ITU, GSMA and the World Bank are read for background and to locate eligible studies they cite. They are not eligible as evidence.

### Search string

One search string, run on title, abstract and keywords: three blocks joined by AND.

```text
/* Block A: where data lives */
( "edge comput*" OR "fog comput*" OR "multi access edge" OR "mobile edge" OR MEC
  OR cloudlet* OR "edge cloud*" OR "cloud comput*" OR "cloud region*" OR "data cent*"
  OR "content delivery network*" OR CDN* OR "internet exchange point*" OR IXP* )

AND

/* Block B: the six themes */
(
  /* Sovereignty */  "data sovereignty" OR "digital sovereignty" OR "data locali*" OR "data residency"
                     OR "cross border data" OR "data transfer*" OR "data governance" OR jurisdiction*
  /* Privacy */      OR privacy OR "personal data" OR "personal information" OR "data protection"
                     OR "privacy preserving" OR "federated learning"
  /* Compliance */   OR complian* OR regulat* OR NDPA OR NDPR OR POPIA
                     OR "Protection of Personal Information Act" OR "Data Protection Act"
                     OR "Malabo Convention" OR GDPR OR "data export*"
  /* Latency */      OR latenc* OR "round trip*" OR RTT OR "response time*" OR "quality of service"
                     OR QoS OR "network performance" OR "real time"
  /* Resilience */   OR resilien* OR outage* OR "fault toleran*" OR "offline first"
                     OR "intermittent connectivity" OR "disconnected operation*" OR "power failure*"
                     OR "cable cut*"
  /* Bandwidth */    OR bandwidth OR backhaul OR "data traffic" OR "traffic reduction"
                     OR "transit cost*" OR "data cost*" OR "international connectivity"
)

AND

/* Block C: Africa */
( Africa* OR "sub Saharan" OR Maghreb OR Sahel OR Algeria OR Angola OR Benin OR Botswana
  OR "Burkina Faso" OR Burundi OR "Cabo Verde" OR "Cape Verde" OR Cameroon
  OR "Central African Republic" OR Chad OR Comoros OR Congo OR "Côte d'Ivoire" OR "Ivory Coast"
  OR Djibouti OR Egypt OR Eritrea OR Eswatini OR Swaziland OR Ethiopia OR Gabon OR Gambia
  OR Ghana OR Guinea OR Kenya OR Lesotho OR Liberia OR Libya OR Madagascar OR Malawi OR Mali
  OR Mauritania OR Mauritius OR Morocco OR Mozambique OR Namibia OR Niger OR Nigeria*
  OR Rwanda* OR "Sao Tome" OR Senegal OR Seychelles OR "Sierra Leone" OR Somalia OR Sudan
  OR Tanzania OR Togo OR Tunisia OR Uganda OR Zambia OR Zimbabwe )
```

**Block A** captures where data is stored and processed, from the edge to distant cloud regions, so that studies comparing local and remote hosting are both found. **Block B** holds the six themes, one group per research question, so every record can be traced to the question it matched. **Block C** names Africa, its regions and all 54 African Union member states, including former names still in use; "Africa*" also covers "South Africa" and "East Africa", and "Guinea" covers Equatorial Guinea and Guinea Bissau.

Phrases are written without hyphens because the databases treat a hyphen and a space alike inside a quoted phrase, so hyphenated spellings are still retrieved. Short acronyms such as MEC, CDN and RTT are ambiguous; the noise they add is removed at selection. The same string is run in every database, with only its syntax translated, and the exact version run in each is archived with the search log.

### Limits

- Publication date: 1 January 2015 to the date of the final search.
- Language: no limit at search; English full text required at selection.
- Document type: no database filter, so that misclassified records are not lost.

### Search peer review

Before it is run, the string is reviewed by a team member who did not draft it, using the PRESS 2015 checklist (McGowan et al., 2016). Changes made in response are recorded.

### Search validation

Before the main search, the team assembles a benchmark set of at least twelve known eligible studies, with at least two for each research question. The string must retrieve all of them. If any is missed, the string is revised, the reason recorded and the test repeated. Final recall against the benchmark set is reported.

### Citation chasing

Backward and forward snowballing from every included study, following Wohlin (2014), until a round yields no new eligible study. Forward citations are taken from Scopus and Google Scholar. Reference lists of relevant reviews are also screened.

### Updating the search

If more than twelve months pass between the search and submission, the search is rerun and new records selected by the same procedure, using an updated SJR file archived on that date.

### Search log

Each search is logged to PRISMA S (Rethlefsen et al., 2021), and the raw export of results is kept.

| Date | Source | Exact string | Fields and filters | Records |
|---|---|---|---|---|
|   |   |   |   |   |

## 07 AppraisaL

### Selection stages

1. **Deduplication.** Automatic in Zotero by DOI and then by title, followed by a manual check.
2. **Venue verification.** Objective checks against EC1 to EC3 using the archived SJR file and Retraction Watch (section 04).
3. **Title and abstract screening.** Against IC1 to IC3 and IC6.
4. **Full text screening.** Against all criteria, recording the reason for every exclusion.

### Reviewers

Every record is screened independently by two reviewers at both screening stages. The lead reviewer screens all records; the records are divided evenly between Oyinebiladou Omemu, Taofeeq Mukhtar Akorede and Elias Derby, who each act as the second reviewer for their share. Screening runs in Rayyan with blinding switched on.

### Calibration

Before each stage, all four reviewers screen the same pilot sample, 50 records at title and abstract and 10 at full text, and agree written rules for borderline cases. Screening proceeds once Fleiss' kappa across the team is at least 0.61, the threshold for substantial agreement (Landis and Koch, 1977). Otherwise the rules are clarified and a new pilot is run.

### Agreement and disagreement

Cohen's kappa with its 95% confidence interval is reported for each reviewer pair and stage, before disagreements are resolved. At title and abstract stage, a record goes forward when either reviewer is unsure. Disagreements are resolved by discussion; if the two reviewers cannot agree, a third team member decides, and the decision and its reason are logged.

### Quality profile

Scoping reviews do not exclude studies for quality, but SALSA asks that the strength of the evidence be made visible. Each included study is therefore profiled against eight questions that work across technical, measurement, legal and policy designs. Yes scores 1, partly 0.5 and no 0.

| ID | Question |
|---|---|
| QA1 | Are the aims and questions clearly stated? |
| QA2 | Is the African context, country or law clearly identified? |
| QA3 | Is the method appropriate to the question and described in enough detail to repeat? |
| QA4 | Is the evidence adequate: measurements, data, system evaluation or primary legal sources? |
| QA5 | Are conclusions supported by the evidence presented? |
| QA6 | Are limitations and threats to validity discussed? |
| QA7 | Are code, data, measurement scripts or legal sources available for others to check? |
| QA8 | Does the study make a clear contribution to at least one research question? |

Scores are banded high (6 or more), moderate (4 to 5.5) or low (below 4). Two team members profile each study independently, and agreement on bands is reported with weighted kappa. Bands are reported alongside every finding and used in the sensitivity check in section 09.

### Flow diagram

A PRISMA ScR flow diagram reports the number of records at each stage, with a separate count for records excluded only because their venue is not Q1.

## 08 Synthesis

### Charting form

| Group | Fields |
|---|---|
| Bibliographic | Study ID, citation, DOI, year, venue, discipline |
| Venue rank | ISSN, SJR categories, quartile, reference year, flag if nearest year used |
| Authorship | Countries of affiliation; whether any author, and the lead author, is affiliated with an African institution |
| Design | Technical evaluation, measurement, empirical, legal analysis or policy analysis |
| Setting | Countries, African Union region, sector, type of service |
| RQ1 Sovereignty | Where data is stored and processed (in country, elsewhere in Africa, outside Africa), provider, jurisdictions involved, transfer routes; who owns the edge infrastructure, who holds the encryption keys, and whether orchestration is open or proprietary |
| RQ2 Privacy | Architecture, privacy technique, what data stays local, whether data is minimised, aggregated or anonymised before it travels, privacy outcome and how it was evaluated |
| RQ3 Compliance | Laws cited, obligations discussed, design requirements derived, compliance mechanisms; what data is exported, to where, and on what legal basis |
| RQ4 Latency | Vantage points, server locations, measured round trip times, method, local or edge comparison; application class, its latency requirement, and whether a regional data centre would meet it |
| RQ5 Resilience | Failure scenario (cable cut, backhaul congestion, power failure, cloud outage), offline or degraded operation, recovery behaviour, measured availability |
| RQ6 Bandwidth | Traffic reduced at the edge, backhaul and transit costs, data costs to users, adaptive behaviour under load |
| Economics | Cost of edge compared with regional or distant cloud, who bears it, and the application that justifies it |
| Propositions | For each of P1 to P6: supports, contradicts, mixed or not relevant, with the passage that justifies the judgement |
| Findings | Key results, limitations, future work |

### Charting procedure

The form and its codebook are piloted by the whole team on five included studies and refined before use, as the charting form is expected to evolve in a scoping review. The lead reviewer charts every study and a second team member checks every entry against the source. Fields a study does not report are marked as not reported; values are never inferred. Changes to the form are logged.

### Numerical summary

Counts and proportions of studies by year, country, region, design, discipline, sector and research question, presented in tables and charts. Latency values are tabulated with their method and vantage points, but not pooled, because measurement methods differ.

### Thematic summary

For each research question, findings are coded and grouped into themes following Thomas and Harden (2008):

1. Line by line coding of the findings of each study.
2. Grouping codes into descriptive themes within each research question.
3. Developing analytical themes that answer the question and link across questions.

Coding is led by Michael Awoniran and checked by a second team member; themes are agreed by the whole team. Each theme is linked to every study that supports it.

## 09 Analysis

### Testing the propositions

Each proposition in section 02 receives one of four verdicts, agreed by the whole team and justified with the studies behind it:

- **Supported:** consistent evidence from several studies, including at least one moderate or high band study.
- **Partly supported:** supported under some conditions, applications or countries but not others; the conditions are stated.
- **Contradicted:** the weight of the evidence points the other way.
- **Insufficient evidence:** too few or too weak studies to judge, which is itself reported as a gap.

The evidence and verdict for each proposition are reported in a single summary table, and every proposition is reported whatever its verdict.

### Evidence gap maps

Two matrices show where evidence exists and where it is missing: research question by country, and research question by study design. Each cell shows the number of studies and their quality bands.

### Cross theme analysis

We examine how the six themes connect: whether studies that move data closer to users report gains in several at once or trade one against another, for example latency against cost, or privacy against bandwidth, and whether legal requirements are ever tested in working systems.

### Sensitivity check

Each analytical theme is reexamined with low band studies removed, and any theme that rests mainly on them is reported as such.

### Equity analysis

We report the share of studies with African affiliated authors and lead authors, to show who produces the Q1 evidence about African data.

### Lessons for builders

Design patterns reported by the included studies, such as local first operation, adaptation under load and reducing data before it travels, are collected into practical guidance, each pattern linked to the evidence behind it and its quality band.

### Research agenda

Gaps are recorded with the studies that reveal them and grouped as geographic, methodological, technical, legal and policy gaps, each with a proposed direction for future research.

### Limitations stated in advance

The selection bias introduced by the Q1 rule is quantified as described in section 04. Publication bias and the English language restriction are discussed. As a scoping review, the work maps evidence and does not estimate effects.

## 10 Reporting and open science

### Reporting standards

The review is reported to PRISMA ScR, including its flow diagram and checklist, and the search to PRISMA S.

### Data availability

The search string and log, the archived SJR file, selection decisions, charting and quality profile sheets, the codebook and any analysis scripts are published on OSF and in the DBMS Engineering Group repository under CC BY 4.0. Raw database exports are shared where the provider's licence allows.

### Software

Zotero for references and deduplication, Rayyan for selection, structured spreadsheets for charting, profiling and coding. Versions are recorded in the repository.

### Ethics

The review uses only published data, so ethical approval is not required.

### Dissemination

The review will be submitted to a peer reviewed journal ranked Q1, consistent with the standard applied to the evidence, and its findings shared openly through DBMS Engineering Group.

### Deviations

Any change to this protocol is dated, explained and listed in the amendments table below, and every deviation is reported in the final review.

## 11 Timeline and amendments

### Timeline

| Phase | Start | End |
|---|---|---|
| Protocol and registration | 11 November 2026 | 20 November 2026 |
| Search and validation | 21 November 2026 | 27 November 2026 |
| Appraisal: selection | 28 November 2026 | 8 December 2026 |
| Synthesis: charting and profiling | 9 December 2026 | 16 December 2026 |
| Analysis | 17 December 2026 | 23 December 2026 |
| Writing and submission | 24 December 2026 | 31 December 2026 |

### Amendments

| Date | Section | Change | Rationale |
|---|---|---|---|
|   |   |   |   |

### References

Arksey, H., and O'Malley, L. (2005). Scoping studies: towards a methodological framework. *International Journal of Social Research Methodology*, 8(1), 19 to 32.

Booth, A., Sutton, A., Clowes, M., et al. (2022). *Systematic Approaches to a Successful Literature Review* (3rd ed.). SAGE.

Grant, M. J., and Booth, A. (2009). A typology of reviews: an analysis of 14 review types and associated methodologies. *Health Information and Libraries Journal*, 26(2), 91 to 108.

Landis, J. R., and Koch, G. G. (1977). The measurement of observer agreement for categorical data. *Biometrics*, 33(1), 159 to 174.

Levac, D., Colquhoun, H., and O'Brien, K. K. (2010). Scoping studies: advancing the methodology. *Implementation Science*, 5, 69.

McGowan, J., Sampson, M., Salzwedel, D. M., et al. (2016). PRESS Peer Review of Electronic Search Strategies: 2015 guideline statement. *Journal of Clinical Epidemiology*, 75, 40 to 46.

Peters, M. D. J., Marnie, C., Tricco, A. C., et al. (2020). Updated methodological guidance for the conduct of scoping reviews. *JBI Evidence Synthesis*, 18(10), 2119 to 2126.

Rethlefsen, M. L., Kirtley, S., Waffenschmidt, S., et al. (2021). PRISMA S: an extension to the PRISMA statement for reporting literature searches in systematic reviews. *Systematic Reviews*, 10, 39.

SCImago. (2026). SJR: SCImago Journal and Country Rank. https://www.scimagojr.com

Thomas, J., and Harden, A. (2008). Methods for the thematic synthesis of qualitative research in systematic reviews. *BMC Medical Research Methodology*, 8, 45.

Tricco, A. C., Lillie, E., Zarin, W., et al. (2018). PRISMA extension for scoping reviews (PRISMA ScR): checklist and explanation. *Annals of Internal Medicine*, 169(7), 467 to 473.

Van den Akker, O. R., et al. (2023). Increasing the transparency of systematic reviews: presenting a generalized registration form. *Systematic Reviews*, 12, 170.

Wohlin, C. (2014). Guidelines for snowballing in systematic literature studies and a replication in software engineering. *Proceedings of EASE 2014*, Article 38. ACM.

Awoniran, Omemu, Akorede and Derby · Version 1.0 · 16 November 2026 · DBMS Engineering Group · https://dbms.engineering

