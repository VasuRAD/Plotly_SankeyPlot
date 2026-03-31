Sankey Plot Builder for CKD Intervention Studies
================================================

Overview
--------
This repository contains a Python script for generating Sankey plots from three
study tables:
- Prebiotic
- Probiotic
- Synbiotic

The script reads the input files, standardizes the required columns, combines
the data, and writes either:
- an interactive HTML Sankey diagram, or
- a static image file such as PNG or SVG.

Repository Contents
-------------------
- build_sankeyplots_newplot.py   Main script
- requirements.txt               Python dependencies
- .gitignore                     Common Git ignore rules for Python projects
- README.txt                     Project documentation

Required Input Columns
----------------------
Each input file must contain these exact columns:
- Study
- CKD
- Intervention
- Biochemical
- Microbiota

Supported Input File Types
--------------------------
- CSV (.csv)
- TSV / TXT (.tsv, .txt)
- Excel (.xlsx, .xls)

Supported Output File Types
---------------------------
- HTML (.html)
- PNG (.png)
- SVG (.svg)
- PDF (.pdf)

Installation
------------
1. Clone the repository:

   git clone <your-repo-url>
   cd <your-repo-folder>

2. Create and activate a virtual environment (recommended):

   python -m venv .venv

   Windows:
   .venv\Scripts\activate

   macOS / Linux:
   source .venv/bin/activate

3. Install dependencies:

   pip install -r requirements.txt

Note:
For PNG, SVG, or PDF export, the script uses Plotly static image export through
Kaleido. The repository is currently pinned to kaleido==0.2.1 because that is the version verified to work for PNG and SVG export with this script.

Usage
-----
Interactive HTML output:

python build_sankeyplots_newplot.py \
  --prebiotic path/to/prebiotic.csv \
  --probiotic path/to/probiotic.csv \
  --synbiotic path/to/synbiotic.csv \
  --layout grouped \
  --output outputs/sankey_output.html

SVG output:

python build_sankeyplots_newplot.py \
  --prebiotic path/to/prebiotic.csv \
  --probiotic path/to/probiotic.csv \
  --synbiotic path/to/synbiotic.csv \
  --layout grouped \
  --output outputs/sankey_output.svg

PNG output with higher export scale:

python build_sankeyplots_newplot.py \
  --prebiotic path/to/prebiotic.csv \
  --probiotic path/to/probiotic.csv \
  --synbiotic path/to/synbiotic.csv \
  --layout grouped \
  --output outputs/sankey_output.png \
  --scale 3

Arguments
---------
--prebiotic   Path to the prebiotic input file
--probiotic   Path to the probiotic input file
--synbiotic   Path to the synbiotic input file
--layout      Sankey layout style:
              - study_first
              - grouped
--output      Output file path
--scale       Export scale for static images

Layout Options
--------------
1. study_first
   Flow:
   Study -> CKD -> Intervention -> Biochemical -> Microbiota

2. grouped
   Flow:
   Category -> Study -> CKD -> Intervention -> Biochemical -> Microbiota

Output
------
- HTML output can be opened in any modern web browser.
- PNG/SVG/PDF output can be used directly in presentations, figures, or papers.

Example Data Workflow
---------------------
1. Prepare three files with the required columns.
2. Run the script with the desired layout.
3. Choose output format by file extension.
4. Review the result and commit the repository to GitHub.

Notes
-----
- Missing or blank values are converted to "N/A".
- Duplicate study labels are preserved by assigning internal unique study IDs.
- Output folders are created automatically if they do not already exist.
- If no output file extension is provided, the script defaults to HTML.

Suggested GitHub Description
----------------------------
Interactive Python tool for building Sankey plots from prebiotic, probiotic,
and synbiotic CKD study summary tables, with HTML and static image export.




**Methods and implementation**
----------------------------

This repository generates Sankey diagrams from study-level tabular inputs using Python 3.10+ with pandas and plotly.graph_objects. Excel input is supported through openpyxl, and static image export is handled with kaleido. The script requires the columns Study, CKD, Intervention, Biochemical, and Microbiota, and it can optionally organize rows into the categories Prebiotic, Probiotic, and Synbiotic. Two layouts are supported: study_first (Study → CKD → Intervention → Biochemical → Microbiota) and grouped (Category → Study → CKD → Intervention → Biochemical → Microbiota).

Nodes are defined categorically within each layer of the Sankey diagram. Study nodes are made unique on a per-row basis using internal row-specific identifiers, so repeated study labels do not collapse into a single node. In contrast, downstream nodes such as CKD stage, intervention, biochemical effect, and microbiota effect are shared whenever the same value appears across rows. Effect direction is taken directly from the input table rather than calculated from numeric values. For biochemical outcomes, the preferred labels are ↑, ↔, and N/A; for microbiota outcomes, the preferred labels are ↑ and N/A. Blank or missing entries are normalized to N/A. Studies with multiple outcomes should therefore be entered as multiple rows, with each row rendered as an independent flow path in the Sankey diagram rather than merged into a single aggregated study branch.
