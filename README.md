# Data Pipeline: Global Countries Data ETL

A robust and production-ready Python-based Extract, Transform, Load (ETL) pipeline that automates the ingestion, structural flattening, feature engineering, and storage of global country demographic and geospatial data. The pipeline fetches live international metrics from the REST Countries public API, standardizes highly nested semi-structured JSON configurations using `pandas`, applies custom analytical transformations, and loads the optimized result into a relational SQLite database via `SQLAlchemy`.

---

## 🛠️ Tech Stack & Dependencies

* **Language:** Python 3.13+
* **Data Engineering & Wrangling:** `pandas`
* **HTTP Network Ingestion:** `requests`
* **Database Abstraction Layer:** `SQLAlchemy`
* **Storage Core:** SQLite 3

---

## 🔄 Architectural Workflow

The system follows a modular, highly decoupled design pattern separating computational concerns into clear transactional boundaries:

```text
 [ REST Countries API ] 
            │ (HTTP GET Request with Bearer Token)
            ▼
 ┌───────────────────┐
 │      Extract      │ ──► Dynamic JSON Payload Retrieval
 └───────────────────┘
            │ (Highly Nested Multi-tier Dict / Array Data)
            ▼
 ┌───────────────────┐
 │     Transform     │ ──► Nested Safe Parsing, Structural Flattening, 
 └───────────────────┘     & Feature Engineering (Population Density)
            │ (Cleaned & Optimized DataFrame)
            ▼
 ┌───────────────────┐
 │       Load        │ ──► Relational DB Engine Schema Mapping
 └───────────────────┘
            │ (SQLAlchemy Core Engine Layer)
            ▼
  [ world_data.db ]  ──► Final SQLite binary file (countries table)
```

---

### ⚙️ Detailed Pipeline Workflow Breakdown

#### 1. Extract Stage
* **Mechanism:** Issues an authenticated, programmatic synchronous `HTTP GET` request targeting the secure REST endpoint (`https://api.restcountries.com/countries/v5`) using an authorization token header context.
* **Payload Ingestion:** Streams the binary API response text dynamically, deserializing it into complex, multi-tiered native Python dictionaries.
* **Resilience:** Monitors and log-asserts data ingestion states, identifying total loaded country records directly upon query completion.

#### 2. Transform Stage
* **Nested Object Sanitization:** Traverses structural JSON matrices safely using continuous logical guards (`has_capital`, `has_currency`). This prevents runtime exceptions (`KeyError`/`IndexError`) when handling countries missing standard administrative centers or sovereign monetary currencies.
* **Feature Engineering:** Programmatically computes an advanced analytical metric—**Population Density** (`Population / Area_SqKm`)—rounding the resulting floated product vector cleanly to two decimal places.
* **Vectorized Data Flattening:**
  * Converts nested integer array properties (`Calling_Code`, e.g., `[7]`) into clean, single-value textual strings (`"7"`).
  * Collapses multi-value structural array strings (`Timezones`, e.g., `['UTC-03:00', 'UTC+03:00']`) into a unified, clean, comma-separated row text block to fulfill **First Normal Form (1NF)** database compliance.

#### 3. Load & Verification Stage
* **DB Abstraction:** Configures a dedicated local dialect SQL database engine instance context via `create_engine("sqlite:///world_data.db")`.
* **Storage Target & Write Strategy:** Persists the final vectorized tabular layout directly into a designated schema table named `countries`. It enforces an `if_exists="replace"` policy, ensuring systemic transactional idempotence across sequential pipeline executions.
* **Verification Block:** Runs post-load query validation statements, extracting critical fields (`Country_Name`, `Capital`, `Latitude`, `Longitude`, `Timezones`) using `pd.read_sql` to assert underlying transactional database integrity.

---

### 📊 Relational Database Schema Blueprint

The generated SQLite binary target (`world_data.db`) hosts the transactional table `countries` configured with the following technical fields:

| Column Name | Database Data Type | Data Engineering Description & Transformation Rules |
| :--- | :--- | :--- |
| `Country_Name` | `TEXT` | Common legal name mapped from the nested API name dictionary. |
| `Region` | `TEXT` | Continental geographic region block. |
| `Subregion` | `TEXT` | Specific localized geographic sub-boundary. |
| `Population` | `INTEGER` | Total national population count metric. |
| `Area_SqKm` | `REAL` | Total country land area context measured in square kilometers. |
| `Latitude` | `REAL` | Spatial coordinate parsed preferentially from capital center or land centroid. |
| `Longitude` | `REAL` | Spatial coordinate parsed preferentially from capital center or land centroid. |
| `Currency_Code` | `TEXT` | International 3-letter currency abbreviation code (e.g., `USD`, `INR`). Defaults to `N/A`. |
| `Currency_Symbol`| `TEXT` | Official graphical currency representation token (e.g., `$`, `₹`). Defaults to `N/A`. |
| `Capital` | `TEXT` | Primary political administrative center city. Defaults to `N/A`. |
| `Calling_Code` | `TEXT` | Cleaned comma-delimited string representing global phone country codes. |
| `Timezones` | `TEXT` | Sanitized text string outlining all structural offsets applicable to the entity. |
| `Population_Density`| `REAL` | **Feature Engineered:** Evaluated population concentration per square kilometer (`0` if area is unavailable). |
