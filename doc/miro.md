# MIRO information for LBCO ontologies

## A. Basics

**A.1 Ontology name (MUST)**
Lightweight BatCAT Core Ontologies (LBCO) - Version December 2026

**A.2 Ontology owner (MUST)**
BatCAT Consortium (Coordinator: Martin Thomas Horsch (NMBU, Norway)); LBCO main contact: Silvia Chiacchiera (STFC/UKRI, UK)

**A.3 Ontology license (MUST)**
[GNU Lesser General Public License v3.0 (LGPL-3.0)](https://spdx.org/licenses/LGPL-3.0-only.html)

**A.4 Ontology URL (MUST)**
https://github.com/HE-BatCAT/lbco/blob/main/batcat.ttl. Also, a file with all modules collated is available [here](https://github.com/HE-BatCAT/lbco/blob/main/all_LBCO_modules_combined/all_lbco_modules_combined.ttl)

**A.5 Ontology repository (MUST)**
https://github.com/HE-BatCAT/lbco

**A.6 Methodological framework (MUST)**
Requirements gathering following [LOT methodology](http://dx.doi.org/10.1016/j.engappai.2022.104755). Development and coverage analysis carried out in parallel. [Mappings](https://github.com/HE-BatCAT/lbco/tree/main/mappings) to external assets and [alignments to TLOs](https://github.com/HE-BatCAT/lbco/tree/main/alignment) are kept separate from LBCO. 

## B. Motivation

**B.1 Need (MUST)**
A light ontology capturing the connections between manufacturing, modelling, and characterization to enable digital twinning of battery manufacturing, for lithium-ion batteries (LiBs) and redox-flow batteries (RFBs).

**B.2 Competition (MUST)**

Battery Domain Ontology (BDO) (previously called BattINFO), led by Simon Clark. [References: [DOI](http://dx.doi.org/10.1002/aenm.202102702), [URL](https://github.com/emmo-repo/domain-battery)]. Battery Value Chain Ontology (BVCO) and its upper level General Process Ontology (GPO). [References: [DOI](http://dx.doi.org/10.1002/aenm.202102702)]. Battery Processing Ontology (BPO) [Reference: [DOI](http://dx.doi.org/10.1016/j.websem.2026.100877)]. Battery Testing Ontology (BTO) [[DOI](http://dx.doi.org/10.1016/j.compind.2024.104203)]. CHAracterization MEthodology Ontology (CHAMEO) [Reference: [DOI](http://dx.doi.org/10.3233/AO-220271)]. Elementary Multiperspective Material Ontology (EMMO) [Reference: [URL](https://github.com/emmo-repo/EMMO)]. OSMO [Reference: [DOI](https://doi.org/10.1007/978-3-030-68597-3)]. W3C SSN/SOSA for sensors/actuators [Reference: [URL](https://www.w3.org/TR/2017/REC-vocab-ssn-20171019/)]. 

BDO is a domain level ontology from the EMMO, and loads a number of modules under it, including CHAMEO. LBCO, wrt BDO and BVCO, contains additional information on patterns such as: the relation between physical objects and their properties, the settings of a battery manufacturing process. OSMO is used in the LBCO modelling module for model granularity level and physical equation type; in addition, LBCO contains concepts for model validation/parametrization processes, and model quality evaluation. Specific mappings of LBCO to CHAMEO, GPO, SOSA and EMMO are given in the mappings and alignment folders, to facilitate interoperability with external/previous assets. Overall, none of the external assets covers all needed aspects (manufacturing, modelling, characterization, twinning, optimization) together for both LiB and RFB, at a lightweight level. See also "Other work" section and Tables 1 and 3 in [the FOIS 2026 paper on LBCO](https://doi.org/10.5281/zenodo.18059132).

**B.3 Target audience (MUST)**
LBCO will support data ingest and retrieval and semantic interoperability within BatCAT tools and with external components. Users of the tools will be practitioners and operators in battery manufacturing, modelling and characterization, as well as business managers.

## C. Scope, requirements, development community

**C.1 Scope and coverage (MUST)**
Concepts are organized in eight modules for: (a) Higher level; (b) Characterization; (c) Manufacturing; (d) Modelling and simulation; (e) Data and metadata; (f) Optimization, decision support, design; (g) Twinning; (h)
Battery (LiB and RFB). The LBCO ontology competency questions, up-to-date with developments, can be found [here](https://github.com/HE-BatCAT/lbco/blob/main/doc/competency_questions.csv). 

**C.2 Development community (MUST)**
BatCAT Consortium (Coordinator: Martin Thomas Horsch (NMBU)).  All authors and contributors are listed in the ontology files. LBCO main contact: Silvia Chiacchiera (STFC/UKRI).

**C.3 Communication (MUST)**
https://github.com/HE-BatCAT/lbco/issues 

## D. Knowledge acquisition

**D.1 Knowledge acquisition methodology (MUST)**
Interviews, questionnaires and interactive workshops with BatCAT consortium and external collaborators. Competency questions were formulated and are updated based on feedback (from users/domain experts and from ontology engineers).

**D.2 Source knowledge location (SHOULD)**
[BatCAT D4.1 (2025)](https://doi.org/10.5281/zenodo.18059018) contains a first version of competency questions, facts and example queries; also a table tracking relations between characterization techniques, instruments and properties (cf. Table 7 therein). The current version of the competency questions is [here](./competency_questions.csv). It has roughly 40 entries, tagged based on the area they pertain to (EXP=Experiment, SIM=Simulation, MAN=Manufacturing, DAT=Data, CRO=cross-area) 

**D.3 Content selection (SHOULD)**
Priority given to concepts relevant to users, with a bottom-up approach.

## E. Ontology content

**E.1 Knowledge Representation language**
OWL 2 DL; DL expressivity ALCHOI(D) (role hierarchy H, nominals O from owl:oneOf enumerations, inverses I, datatypes D; no number restrictions, no transitivity). [Note: Not in EL, QL or RL (uses owl:allValuesFrom, owl:unionOf, owl:oneOf with several individuals, inverses)]

Source: Checked with [ROBOT](https://doi.org/10.1186/s12859-019-3002-3) 1.9.7 validate-profile and the OWL API DL expressivity checker on the 8 modules merged.

**E.2 Development environment (OPTIONAL)**
[Protégé](http://dx.doi.org/10.1145/2757001.2757003) for development, [OOPS!](http://dx.doi.org/10.4018/ijswis.2014040102), [FOOPS!](http://ceur-ws.org/Vol-2980/paper321.pdf) for evaluation.

**E.3 Ontology metrics (SHOULD)**
LBCO overall contains 280+ classes, 45+ object properties, 10+ data properties, 85+ individuals. There are 1500+ axioms, of which 540+ are class axioms and 120+ property axioms (domain, range, subproperty, etc).

**E.4 Incorporation of other ontologies (MUST)**
No external ontology is imported via owl:imports: LBCO modules only import lbco:higher (and modelling imports lbco:data). External terms reused directly: osmo:physical\_equation\_type (OSMO, VIMMP) in modelling.ttl, plus the annotation vocabularies DC Terms, SKOS, VANN. Alignments and mappings to external ontologies are kept in separate files ([alignment/](https://github.com/HE-BatCAT/lbco/tree/main/alignment): EMMO 1.0.2 via awe.ttl, plus draft DOLCE-Lite, EMMO-Lite, EVMPO/VIPRS; mappings/: CHAMEO, GPO, SOSA, ASP), and snapshots of the external assets are in [external/](https://github.com/HE-BatCAT/lbco/tree/main/external)

**E.5 Entity naming convention (MUST)**
Singular nouns are used. Properties given as verbs, third person. snake_case is used as follows:
- Individuals: all upper case
- Classes: all lower case
- Properties: all lower case

**E.6 Identifier generation policy (MUST)**
Identifiers are meaningful. The URIs prefix is from W3ID.

**E.7 Entity metadata policy (MUST)**
A label (rdfs:label) must be present for each class/property, optionally synonyms (skos:altLabel) are given if needed. Individuals whose local name is self-explanatory (e.g. lbco:PLANNED, lbco:NEW) may omit the label (rdfs:label).

[Note: labels are currently missing for some classes and properties, can be generated from the local names by turning underscores into spaces and capitalizing the first letter, e.g. calendering_speed -> 'Calendering speed')]

**E.8 Upper ontology (MUST)**
No single upper ontology used to avoid strong ontological commitment. Alignments to TLOs provided, in particular to the EMMO, via the higher module ([see here](https://github.com/HE-BatCAT/lbco/blob/main/alignment/awe.ttl)).

**E.9 Ontology relationships (MUST)**
In the higher module, these main object properties are defined (in alphabetical order): answers, follows, has\_input, has\_output, has\_part, has\_participant, has\_property, is\_compatible\_with, is\_incompatible\_with, is\_output\_of, uses\_method. In the lower modules, more specific properties were defined. 

Rationale: the higher-module properties mirror the main families of relations found in TLOs (parthood: has\_part; participation: has\_participant; process input/output: has\_input, has\_output, is\_output\_of; temporal order: follows; quality: has\_property), so that LBCO can be aligned to any TLO without committing to one; this is confirmed by the EMMO alignment, where each of them maps to an EMMO relation (awe.ttl, 6 axioms). The remaining ones (answers, uses\_method, is\_compatible\_with / is\_incompatible\_with) were introduced for the BatCAT competency questions and user stories. More specific properties in the lower modules (e.g. has\_process\_kpi, observes, measures) follow the same need.

**E.10 Axiom patterns (MUST)**
Recurring patterns: 1) process I/O: process subclasses with 'has\_input some X' / 'has\_output some Y', plus 'has\_setting some' for process parameters; 2) composition: 'has\_part some' for physical objects; 3) properties: 'has\_property some Q' with Q a lbco:physical\_quantity; 4) sensors: 'observes only/some Q'; 5) value sets: status and level classes defined as owl:oneOf enumerations of individuals (e.g. physical\_object\_status = {NEW, OK, BROKEN, AGED}); 6) process sequencing: 'follows\_directly only/some' for manufacturing steps; 7) KPIs/design parameters: 'has\_process\_kpi / has\_product\_kpi / has\_product\_design\_parameter some'.


**E.11 Dereferenceable IRIs (SHOULD)**
All LBCO URIs are resolvable, thanks to the persistent prefix https://w3id.org/batcat{/}

## F. Managing Change

**F.1 Sustainability plan (MUST)**
BatCAT project is running till June 2027, and LBCO will be actively developed and maintained by the BatCAT consortium until then. Maintainance after project will rest with the ontology authors.

**F.2 Entity deprecation strategy (MUST)**
If an entity is no longer wanted, it is kept and deprecated. Deprecated entities are annotated with 'owl:deprecated true' (OWL 2), and their label prefixed with '(obsolete)'. Where needed, a pointer is added to their replacement with dcterms:isReplacedBy, and a rdfs:comment giving the reason.

**F.3 Versioning policy (MUST)**
The LBCO set overall is versioned by "Month Year" (cf. [batcat.ttl](https://github.com/HE-BatCAT/lbco/blob/main/batcat.ttl) container), each module is versioned separetely using a X.Y.Z version.

## G. Quality Assurance

**G.1 Testing (MUST)**
LBCO was tested using reasoners (e.g., FACT++ 1.6.5, that processed it in ~200 ms, HermiT 1.4.3.456 in ~1.1 s) and [OOPS!](http://dx.doi.org/10.4018/ijswis.2014040102) and it is logically consistent, with no unsatisfiable class. It does answer the competency question listed (cf. C.1 above). LBCO merged with the EMMO alignment (awe.ttl), the EMMO 1.0.2-based ecosystem (external/ecb-inferred.ttl), SOSA, the SOSA–EMMO alignment and map2sosa.ttl is also consistent, with all bridged classes satisfiable. 

**G.2 Evaluation (MUST)**
The ontology answers the competency questions listed (cf. C.1 above).

**G.3 Example of use (MUST)**
Example scenarios and SPARQL queries are given in [scenarios/](https://github.com/HE-BatCAT/lbco/tree/main/scenarios). The examples topics include: LiB manufacturing (focused on assemblying and SEI formation steps) and characterization from [BatCAT D1.3 data](https://doi.org/10.5281/zenodo.21040207); modelling and twinning for the forming and ageing steps (model sources: [URL](https://github.com/HE-BatCAT/formation_recommendation_system) and [DOI](https://doi.org/10.5281/zenodo.21041026)); prototypical examples for method selection and resource allocation (optimization).

**G.4 Institutional endorsement (OPTIONAL)**
N/A

**G.5 Evidence of use (MUST)**
The [BatCAT - Battery Cell Assembly Twin Horizon 2020 project](http://dx.doi.org/10.3030/101137725)

### References

[1] N. Matentzoglu, J. Malone, C. Mungall, C. et al. MIRO: guidelines for minimum information for the reporting of an ontology. J Biomed Semant 9, 6 (2018). [DOI](https://doi.org/10.1186/s13326-017-0172-7)

[2] N. Matentzoglu et al., MIRO GitHub repository, Accessed 15 December 2026. [URL](https://github.com/owlcs/miro/tree/master)