# Dataset Characterization: Geographic Database of the Distributor (BDGD)

| Metadata | Details |
| :--- | :--- |
| **Status** | Draft |
| **Date** | 2026-04-13 |
| **Authors** | Luiggi Botão Ribeiro Júnior; Maria Tereza |
| **References** | `high-level-layered-architecture-srs.md`; `00-srs-data-governance-and-processing-modules.md`; `data-requirements-by-layer.md` |

## 1. Overview and Formats

* **Source:** ANEEL Open Data Portal (SIG-R / PRODIST Module 10).
* **Main structure:** Geodatabase file (`.gdb`) per distributor, gathering geographic layers and supporting tables; complementary resources on the portal may also appear in `.csv` / `.zip` (for example, subsets of consumer units). The BDGD must be provided as a digital file in ESRI shapefile (`.shp`) or dBase (`.dbf`) format, depending on the entity type.
* **Purpose:** Regulatory representation of the distribution grid, assets, users, connectivity, and energy/continuity quantities.

## 2. Existing Layers and Tables

In the BDGD model, the database is divided between geographic entities (layers with spatial geometry) and non-geographic entities (tables linked by keys).

### 2.1 Geographic Layers (Examples by Category)

| Category | Usual Acronyms | Feature Type | What It Represents |
| :--- | :--- | :--- | :--- |
| **Areas and boundaries** | ARAT, CONJ, SUB | Polygons | Official operating area, consumer unit clusters, and substation |
| **Users / Connections** | UCBT, UCMT, UCAT, UGBT, UGMT, UGAT | Points | Connection points or location of consumer and generation units by voltage level |
| **Grid / Infrastructure** | PONNOT, SSDBT, SSDMT, SSDAT | Point / Lines | Support structures (poles/towers) and physical layout of grid segments by voltage level |
| **Field equipment** | UNTRAT, UNTRMT, UNREMT, UNREAT, UNSEBT, UNSEMT, UNSEAT, UNCRBT, UNCRMT, UNCRAT | Points | Spatial location of transformers, regulators, disconnectors, and compensators by voltage level |

### 2.2 Non-Geographic Tables (Examples by Category)

| Category | Usual Acronyms | What It Represents |
| :--- | :--- | :--- |
| **Circuits and branches** | CTAT, CTMT, RAMLIG, SEGCON | Record of high- and medium-voltage circuits/feeders, service drops, and conductor arrangements |
| **Substation equipment** | BAR, BAY | Busbars and bays (functional set of specific equipment) |
| **Equipment types** | EQTRAT, EQTRMT, EQRE, EQSE, EQCR, EQME, EQTRM | Data on transformer entities and devices, regulators, reactive devices, and measurement information |
| **Lighting and curves** | PIP, CRVCRG | Public lighting points and load curve typologies/profiles |
| **Energy and metadata** | BASE, BE, EP, PT, PNT | Dataset reference dates and regulatory tables for balance, passing energy, and losses |

## 3. Attributes and Meanings

The attributes frequently cited among the entity data:

* **Identification (e.g., `COD_ID`, `DIST`):** Data present in almost all entities, consisting of text or an external code used to identify the installation and the distributor.
* **Topology and electrical connection (e.g., `CTMT`):** Data present in grid, equipment, and user entities, indicating the circuit/feeder, substation, cluster, coupling point, or associated structure for each element.
* **Tariff and registration classification (e.g., `CLASS_SUB`):** Data present in user entities, indicating the class/subclass, tariff modality, registration status, connection phase, and connection date.
* **Physical and electrical parameters (e.g., `CAR_INST`):** Data present in equipment, conductor, and generating/consumer unit tables, indicating nominal voltage, power/capacity, installed load, and impedances/characteristics of conductors and equipment.
* **Operational and regulatory quantities (e.g., `ENE_01`):** Data present in user entities and in energy and loss tables, indicating monthly active energy series, continuity indicators, and loss/balance portions.

## 4. Data Types, Units, and Codes Used

### Data Types
* **Text / Identifiers:** Alphanumeric strings of fixed or limited length (used in keys, codes, and descriptions).
* **Integers:** Counters, binary flags/indicators, and domain codes.
* **Decimals:** Continuous quantities (power, energy, indication, coordinates).
* **Dates / Temporal references:** Connection dates or submission competence periods.
* **Geometry:** Spatial property of geographic layers that have vector features (point, line, polygon).

### Expected Units (check per column in the DDA)
* **Voltage:** V or kV.
* **Current:** A.
* **Power / demand / load:** kW, kVA, or kvar.
* **Energy:** kWh (or MWh, depending on the table).
* **Length:** m or km.
* **Time / continuity:** hours or dimensionless counts.

### Codes and Domains
Standardized codes linked to domain tables in the ANEEL Data Dictionary (DDA) of SIG-R, replacing words.

## 5. How the Information Relates

Entities also relate to each other through shared installations, which can be analyzed by checking the distributor code (`COD_ID`), for example.

