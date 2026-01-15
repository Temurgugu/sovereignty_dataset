# Dataset Description

This dataset documents **sovereignty events** for **all European countries and all former USSR countries**, focusing on **modern statehood from the 19th and 20th centuries**. It records key moments of **first independence, loss of independence, and restoration (second independence)** using a standardized, event-based structure.

Each row represents a **single sovereignty event**, rather than a country summary. This structure enables precise **timeline and Gantt-chart visualizations**, comparative historical analysis, and reuse in **policy-oriented or academic research**.

The dataset combines internationally recognized independence dates with documented cases of **annexation, incorporation, or state dissolution** that resulted in a loss of sovereign statehood. Restoration events follow the **state continuity doctrine**, whereby countries legally define later independence as the re-establishment of a previously existing state.

---

## Dataset Structure

### Columns

- **country_name** – Official short country name  
- **iso3** – ISO 3166-1 alpha-3 country code  
- **year** – Year of the sovereignty event  
- **status** – One of:  
  - `First Independence`  
  - `Loss of Independence`  
  - `Second Independence`  
  - `X` (no loss or restoration in the modern period)  
- **notes** – Brief factual description of the event

---

## Methodological Note

“Loss of independence” is defined as **annexation, incorporation, or dissolution** resulting in the termination of sovereign statehood under international law. Temporary military occupation without legal termination of sovereignty is excluded unless accompanied by formal incorporation.

