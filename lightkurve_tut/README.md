# Lightkurve: Searching for Data Products

A Python and Jupyter Notebook project exploring how to search for and inspect Kepler, K2, and TESS astronomical data products (Target Pixel Files, Light Curves, and Full Frame Images) using NASA's [`lightkurve`](https://lightkurve.github.io/lightkurve/) package.

Based on the official [Lightkurve "Searching & downloading Kepler, K2, and TESS data" tutorial](https://lightkurve.github.io/lightkurve/tutorials/1-getting-started/searching-for-data-products.html).

## Repository Contents

* `fetch_mission_data.ipynb` - Jupyter Notebook with code examples and search outputs for targets such as `KIC 3733346` and `TRAPPIST-1`.
* `using_light_curve.ipynb` - Jupyter Notebook with code examples to plot light curve files and access light curve metadata.
* `using_target_pixel_files.ipynb` - Jupyter Notebook with code examples to download and plot target pixel files and access target pixel file metadata.
* `plotting_target_pixel_files.ipynb` - Jupyter Notebook with code examples to plot target pixel file background and extract and plot flux from a target pixel file.
* `requirements.txt` - Exact Python package dependencies needed to reproduce the environment.

## Setup & Installation

1. Clone the repository and navigate into the project folder:
    ```bash
    git clone https://github.com/mjsovich/lightkurve_projects.git
    cd lightkurve_projects
    cd lightkurve_tut
    ```

2. Create and activate a virtual environment:
    * **Windows (PowerShell):**
        ```powershell
        python -m venv .venv
        .\.venv\Scripts\Activate.ps1
        ```
    * **macOS / Linux:**
        ```bash
        python3 -m venv .venv
        source .venv/bin/activate
        ```
3. Install the required packages
    ```bash
    pip install -r requirements.txt
    ```

## Usage

1. Launch JupyterLab from your activated terminal:
    ```bash
    jupyter lab
    ```
2. Open `fetch_mission_data.ipynb` 
3. Select the virtual environment's Python kernel and run the cells sequentially to query the Mikulski Archive for Space Telescopes (MAST) for Kepler and K2 observations.

## Resources

This project relies on [Lightkurve](https://github.com/lightkurve/lightkurve), an open-source Python tool for Kepler and TESS data analysis ([Lightkurve Collaboration, 2018](http://adsabs.harvard.edu/abs/2018ascl.soft12013L)).