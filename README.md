# Python for Geospatial Data Processing and Spatial Analysis

**Student:** Ibrahim Oladeni

**Course:** GIST 604B – Open Source GIS

**Module:** Python for Geospatial Analysis

**University of Arizona**

## Project Description

This project demonstrates the application of Python and open-source geospatial libraries for spatial data management, processing, analysis, and visualization. The assignment explores reproducible geospatial programming workflows using Pandas, GeoPandas, Rasterio, Matplotlib, and Jupyter Notebooks to work with tabular, vector, and raster datasets.

## Tools and Technologies

- **Python** – Programming language for data processing and spatial analysis.
- **Pandas** – Tabular data manipulation, filtering, aggregation, and table joins.
- **GeoPandas** – Vector data management and spatial analysis.
- **Rasterio** – Raster data reading, processing, and analysis.
- **Matplotlib** – Data visualization and thematic mapping.
- **Jupyter Notebook** – Interactive programming, analysis, and documentation.
- **pytest** – Automated testing and validation of Python functions.
- **uv** – Python package and dependency management.
- **Git and GitHub** – Version control and repository management.
- **GitHub Codespaces** – Cloud-based development environment.

## What I Did

- Used Pandas to import, manipulate, filter, join, and analyze tabular datasets.
- Applied GeoPandas to manage vector geometries, perform spatial operations, and transform coordinate reference systems.
- Worked with raster datasets using Rasterio, including windowed reading and masking raster data with vector geometries.
- Created maps and analytical visualizations using Matplotlib and documented geospatial programming workflows in Python and Jupyter Notebooks.
- Used automated testing, dependency management, Git, and GitHub Codespaces to support reproducible and reliable geospatial workflows.

## How to View / Run

### View the Repository

The project is available on GitHub:

https://github.com/Olalab25/gist604b-python-fa26

### Clone the Repository

Open a terminal and execute:

```bash
git clone https://github.com/Olalab25/gist604b-python-fa26.git

cd gist604b-python-fa26
```

### Set Up the Python Environment

Install the required project dependencies using uv, provided the repository includes a compatible project configuration:

```bash
uv sync
```

### Run Using GitHub Codespaces

1. Open the GitHub repository.
2. Click the green **Code** button.
3. Select the **Codespaces** tab.
4. Create or open an existing Codespace.
5. Install the required dependencies.
6. Open the Python scripts or Jupyter Notebooks.
7. Execute the notebook cells in sequential order and review the analytical outputs.

### Run Automated Tests

Execute the available tests using pytest:

```bash
uv run pytest -v
```

The automated tests help verify that implemented Python functions produce the expected results.

## Repository Structure

The project resources support Python-based geospatial programming and include the following types of files:

- **Python scripts (`.py`)** – Functions and workflows for data processing and analysis.
- **Jupyter Notebooks (`.ipynb`)** – Interactive exercises, code, explanations, and visualizations.
- **`tests/`** – Automated tests for validating Python implementations.
- **Spatial and tabular datasets** – Input data used in geospatial programming exercises.
- **Environment configuration files** – Python dependencies and development environment settings.
- **`README.md`** – Project overview, documentation, and execution instructions.

## Key Concepts and Skills

| Concept | Application |
| --- | --- |
| Pandas DataFrame | Tabular data management and analysis |
| GeoPandas GeoDataFrame | Spatial data management and geometry operations |
| Data joins | Combining information from multiple datasets |
| CRS transformation | Aligning datasets in compatible coordinate reference systems |
| Spatial analysis | Investigating geographic relationships |
| Raster windowing | Efficiently reading subsets of raster datasets |
| Raster masking | Extracting raster data within an area of interest |
| Data visualization | Creating maps, graphs, and analytical outputs |
| Automated testing | Validating Python functions and analytical results |
| Reproducibility | Maintaining consistent development environments |

## References

- Python: https://www.python.org/
- Pandas: https://pandas.pydata.org/docs/
- GeoPandas: https://geopandas.org/
- Rasterio: https://rasterio.readthedocs.io/
- Matplotlib: https://matplotlib.org/
- Jupyter Notebook: https://jupyter.org/
- pytest: https://docs.pytest.org/
- uv: https://docs.astral.sh/uv/

## Acknowledgments

This project was completed as part of the GIST 604B – Open Source GIS course at the University of Arizona to demonstrate the application of open-source Python libraries to geospatial data science, spatial analysis, and reproducible GIS workflows.
