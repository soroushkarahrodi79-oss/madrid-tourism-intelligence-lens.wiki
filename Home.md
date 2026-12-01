# Madrid Urban Evidence Lens

### Open Geospatial Intelligence · Urban Research · Territorial Evidence

**Knowledge Base V1.0**

> From spatial data to territorial understanding.
> From territorial understanding to verifiable evidence.

Madrid Urban Evidence Lens (Lens) is an independent, research-oriented geospatial platform for understanding Madrid through public data, interactive cartography and reproducible spatial methods. Its purpose is not only to visualise the city, but to help investigate, compare and document territorial processes, keeping every conclusion connected to its source, method and limits.

[Repository](https://github.com/soroushkarahrodi79-oss/madrid-tourism-intelligence-lens) · [Technical documentation](https://github.com/soroushkarahrodi79-oss/madrid-tourism-intelligence-lens/tree/main/docs) · [Issues](https://github.com/soroushkarahrodi79-oss/madrid-tourism-intelligence-lens/issues) · [Pull requests](https://github.com/soroushkarahrodi79-oss/madrid-tourism-intelligence-lens/pulls) · [Actions](https://github.com/soroushkarahrodi79-oss/madrid-tourism-intelligence-lens/actions)

---

## Contents

1. [Identity and purpose](#1-identity-and-purpose)
2. [Research domains](#2-research-domains)
3. [Capabilities and maturity](#3-capabilities-and-maturity)
4. [Scientific framework](#4-scientific-framework)
5. [Data governance and evidence](#5-data-governance-and-evidence)
6. [Architecture](#6-architecture)
7. [Users and applications](#7-users-and-applications)
8. [Roadmap and decisions](#8-roadmap-and-decisions)
9. [Sources of truth](#9-sources-of-truth)
10. [Citation, licensing and disclaimer](#10-citation-licensing-and-disclaimer)

---

## 1. Identity and purpose

**Mission.** Turn heterogeneous territorial data into accessible, interpretable and verifiable spatial evidence that supports urban research, tourism planning and territorial decision-making.

**Vision.** An open, scientifically grounded geospatial research infrastructure for understanding, monitoring and comparing urban territories. Madrid is the primary research environment; transferability to other territories is a long-term objective, not a current claim.

**Strategic objectives**

1. Integrate territorial information within a coherent spatial framework.
2. Provide transparent and reproducible geospatial analysis.
3. Improve the interpretation of urban and tourism-related processes.
4. Support spatial and temporal comparison across territorial units.
5. Bridge academic research, geospatial technology and territorial management.
6. Make complex evidence accessible without compromising scientific integrity.

**What Lens connects**

| Dimension | Purpose |
|---|---|
| Observation | What exists and where. |
| Analysis | Spatial patterns, relationships and differences. |
| Comparison | Territorial and temporal variation. |
| Evidence | Sources, methods, results and limitations behind each conclusion. |

Lens complements official cartographic portals and general-purpose GIS software; it does not replace them.

---

## 2. Research domains

| Domain | Core question |
|---|---|
| Urban intelligence | How is the city structured, distributed and transformed? |
| Tourism geography | Where does tourism activity concentrate and how does it evolve? |
| Territorial planning | How do planning instruments and land uses shape the territory? |
| Network accessibility | How does the street network shape access to services? |
| Spatial inequality | How do territorial conditions and accessibility differ between areas? |
| Socioeconomic geography | How are population and socioeconomic characteristics distributed? |
| Temporal urban analysis | What changes appear in historical spatial information? |
| Remote sensing | How can remotely sensed data support urban observation? |
| Geospatial engineering | How can spatial workflows be made reliable and reproducible? |

These domains define scope. They do not imply that every question has been addressed or validated.

---

## 3. Capabilities and maturity

Each capability is classified by its actual maturity, not by its ambition.

| Classification | Meaning |
|---|---|
| Operational | Available for its documented intended use. |
| Validated pilot | Evaluated within an explicitly defined scope. |
| Experimental | Implemented or tested, but not validated for broader interpretation. |
| Planned | Proposed, not implemented. |
| Archived | Discontinued; kept for traceability. |

| Capability | Analytical purpose | Maturity |
|---|---|---|
| Network Reach | Network-based reach from a point, compared with straight-line distance. | Operational, **one neighbourhood only (San Isidro)** |
| Network Compare | Compare two network-based reach results. | Engine tested on the real graph; **not yet in the interface** |
| Network Evidence | Accessibility and proximity gaps through documented research workflows. | Validated pilot (San Isidro) |
| Time Machine | Compare historical orthophotography. | [X] confirm |
| Territorial Exploration, Urban Planning, Socioeconomic layers | Contextual territorial information. | [X] confirm per layer |
| Evidence Replay, Spatial Command, LiDAR and 3D | Traceability, spatial commands, elevation and morphology. | [X] confirm per module |

Maturity labels must be checked against repository documentation and releases before publication. The existence of a capability does not imply citywide coverage, scientific validation or production readiness.

**Worked example of why this matters.** In the San Isidro pilot, the typical network route is about 1.35 times the straight-line distance, and at 500 m, 465 of 2,636 addresses are inside the radius in a straight line but outside it by network. A straight-line buffer is therefore not a safe proxy for access.

---

## 4. Scientific framework

Analytical conclusions must remain connected to their evidence. Each research proposal follows the same path and ends in an explicit decision, including the option to stop.

```mermaid
flowchart TD
    Q["Research question<br/>and intended use"] --> D["Data identification<br/>and suitability"]
    D --> H["Spatial harmonisation<br/>and method"]
    H --> V["Validation and<br/>sensitivity analysis"]
    V --> X{"Decision"}
    X -->|GO| E["Documented evidence<br/>and publication"]
    X -->|MODIFY| H
    X -->|DEFER| B["Backlog"]
    X -->|NO-GO| N["Recorded negative result"]
```

A NO-GO is a legitimate research outcome when the evidence supports it.

| Decision | Meaning |
|---|---|
| GO | Evidence supports proceeding within the defined scope. |
| MODIFY | Methodological or technical changes are required. |
| DEFER | Valuable, but not an immediate priority. |
| NO-GO | Current evidence does not justify proceeding. |

**Principles**

- Evidence before interpretation; observation, inference and hypothesis kept separate.
- Transparent provenance and explicit assumptions.
- Reproducible computation; validation proportional to intended use.
- Uncertainty and limitations communicated next to the result.

**Methodological safeguards:** modifiable areal unit problem and scale effects; positional accuracy; routing and network-representation assumptions; indicator comparability; coverage and selection bias; ecological fallacy; association is not causation. A method's sophistication must be justified by the question, not by novelty.

---

## 5. Data governance and evidence

Data is a research asset whose origin, quality, limits and conditions of use must be documented.

| Attribute | Required information |
|---|---|
| Provenance | Original provider and source. |
| Coverage | Reference date or period; geographic extent and territorial unit. |
| Resolution | Spatial, temporal or statistical granularity. |
| Processing | Every transformation applied to the original data. |
| Quality | Known limitations and validation results. |
| Licence | Conditions of use, attribution and redistribution. |
| Version | Dataset edition or identifiable snapshot. |
| Reproducibility | Where the code and documentation live. |

**Principles**

- Prefer authoritative, traceable sources; keep original and derived data distinct.
- Treat missing values as unknown, never as zero.
- Do not combine incompatible spatial or temporal measurements without saying so, and show both reference dates when periods differ.
- Respect licences; do not publish unnecessary sensitive or individual-level information.
- A convincing map is not evidence of data quality.

**Evidence boundaries.** A passing software test shows that a defined computation works under the tested conditions, not that the scientific interpretation is correct. A validated local pilot must not be presented as a validated citywide method.

**An output should be accompanied by:** research question and intended use; provenance and versions; method; code or reproducible workflow; validation; results and interpretation; known limitations; licence; and a persistent reference when one exists.

---

## 6. Architecture

Data flows in one direction, from public sources to published artefacts, and a validation gate sits before publication. Source refreshes are proposed as pull requests and never pushed directly.

```mermaid
flowchart LR
    S["Public sources<br/>(INE, municipal data,<br/>OpenStreetMap, geoportal)"] --> B["Reproducible builders<br/>(scripts)"]
    B --> A["Versioned data artefacts<br/>with source, date and limits"]
    A --> G{"Validation gate<br/>(integrity checks)"}
    G -->|pass| P["Static web viewer<br/>(GitHub Pages)"]
    G -->|fail| K["Publication blocked,<br/>previous version stays online"]
    R["Scheduled refresh"] -.->|opens a pull request| B
```

**Engineering principles:** modular code with data, analysis and presentation separated; version control and automated verification; explicit handling of unsupported cases (the viewer abstains rather than guess); minimal, justified dependencies; interfaces that stay accessible and honest about uncertainty.

**Sustainability.** Lens favours a static site, scheduled monthly refreshes instead of continuous processing, small dependencies and public data already published, so the computational and maintenance footprint stays proportionate to the use.

**Technology policy.** A new technology is adopted only if it clearly improves validity, reliability, reproducibility, accessibility, maintainability or utility. AI, machine learning and advanced visualisation are enabling tools, not project goals.

---

## 7. Users and applications

| User | Typical use |
|---|---|
| Academic researchers | Spatial research and methodological experimentation. |
| GIS professionals | Exploration, indicator interpretation, workflows. |
| Urban planners | Contextual analysis of planning units. |
| Tourism professionals | Spatial distribution and destination analysis. |
| Public administrations | Exploratory evidence for planning. |
| Students | Applied GIS and urban geography. |
| Citizens | Understanding neighbourhoods through public information. |

**Illustrative questions:** How do accessibility conditions differ between neighbourhoods? How do network-based measures differ from straight-line distances? How sensitive is a conclusion to spatial aggregation? Which indicators support an interpretation, and which are insufficient? Feasibility depends on data, method and validation.

Lens supports decisions; it does not replace professional judgement, official planning instruments or legally authoritative information.

---

## 8. Roadmap and decisions

Priorities follow scientific relevance, usefulness and feasibility. A proposal should show a clear problem, an intended user, usable data, a defensible method, an achievable validation and a proportionate maintenance cost.

| Horizon | Focus |
|---|---|
| Foundation | Reliability, documentation, data governance, reproducibility. |
| Consolidation | Strengthen and validate existing capabilities. |
| Expansion | Extend justified methods to more territorial contexts. |
| Research | Develop and evaluate new spatial approaches. |
| Transfer | Publications, collaboration, practical application. |

These are strategic directions, not delivery dates. The active roadmap lives in [GitHub Issues](https://github.com/soroushkarahrodi79-oss/madrid-tourism-intelligence-lens/issues).

---

## 9. Sources of truth

| Resource | Role |
|---|---|
| Repository and `docs/` | Implementation, architecture, methods, version-controlled records. |
| Issues and pull requests | Tasks, proposals, decisions and review history. |
| GitHub Actions | Automated verification and deployment records. |
| Releases and research archives | Identifiable versions and persistent outputs. |
| This Wiki | Orientation and conceptual knowledge only. |

The Wiki does not replace version-controlled documentation or authoritative evidence. Update it when a significant capability, validated method, published artefact, architectural decision or interpretation limit changes; routine fixes do not need a Wiki edit.

---

## 10. Citation, licensing and disclaimer

**Project:** Madrid Urban Evidence Lens, an independent geospatial and territorial research project.
**Author and maintainer:** Soroush Karahrodi ([ORCID 0009-0003-8495-4601](https://orcid.org/0009-0003-8495-4601))
**Repository:** https://github.com/soroushkarahrodi79-oss/madrid-tourism-intelligence-lens

When citing Lens: use the metadata in `CITATION.cff`; identify the commit or release used (the early `v0.1.0` tag describes a previous version of the application, so prefer a commit until a new release exists); cite the relevant method and output, and the DOI when one exists; credit the original data providers; and report the relevant limitations.

Code, data and research artefacts do not share a single licence. For example, the street graph derives from OpenStreetMap and carries ODbL obligations. Check each component before reuse.

**Disclaimer.** Lens is an independent research initiative. It is not an official municipal cartographic service, a legally authoritative planning system or a statistical authority. Judge each output by its documented data, method, validation scope and intended use.

---

> A map shows where.
> Spatial analysis investigates how and why.
> Scientific evidence establishes what can reasonably be concluded.

**Observe. Analyse. Compare. Validate. Understand.**

Knowledge Base V1.0 · December 2026
