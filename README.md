# SCIA OpenAPI and ADM Jupyter Notebook

This repository provides a Jupyter notebook that demonstrates how to use SCIA Engineer's Open API and Analysis Data Model (ADM) with Python. It is designed for structural engineers who work in VS Code, are proficient in Python, and want to leverage SCIA Engineer's powerful API from a Python environment.

## Target Audience

This notebook is intended for structural engineers who:

-   Use VS Code as their development environment.
-   Are comfortable with Python programming.
-   Want to automate or extend SCIA Engineer workflows using the Open API.

This notebook uses the `pythonnet` library to interface with SCIA's C# assemblies, enabling seamless
integration between Python and SCIA Engineer's API. It guides you through the following workflow:

## Environment Setup

1.  **Clone this repository** and open it with VS-Code:

    ```shell
    code open-api-adm-jupyter
    ```

2.  **Install VS Code Extensions**: The extensions.json file is included in the repo, so VS-Code
    should notify you about installing all recommended extensions as soon as you open the repo.
    The extensions include  Python and Jupyter notebook support, including Python language tools, linting, and Jupyter integration.

3.  **Install Python**: If you haven't done yet. Either download the installer yourself
    or use winget:

    ```shell
    winget install Python.Python.3
    ```

4.  **Create virtual python environment**: All required Python packages are listed in requirements.txt.
    Make sure to consider them when creating the environment.

    If you installed all recommended extensions as described in point 2, you can create the environment
    directly in VS-Code:

    1.  Press CTRL+SHIFT+P
    2.  Type `Python: Create Environment`
    3.  Follow the instructions

    Alternatively, you can create a virtual environment with venv with this command prompts:

    ```shell
    python -m venv .venv
    .venv\Scripts\activate
    pip install -r requirements.txt
    ```

5.  **Run the notebook**. Make sure to use the created virtual environment as notebook's kernel.

## Notebook Content Overview

The notebook provides a practical example of how to build, analyze, and extract results from a
structural model using Python and SCIA Engineer's Open API.

### 1. Analytical Model Creation with ADM

-   Imports all necessary Python and .NET modules.
-   Reads SCIA installation paths from the Windows registry.
-   Loads references to SCIA's ADM and OpenAPI assemblies.
-   Builds an analytical model step-by-step:

    *   Defines materials and cross-sections.
    *   Creates nodes, members, supports, and loads.
    *   Assembles load cases and combinations.
    *   Validates the model.

### 2. Sending the Model to SCIA and Retrieving Results

-   Starts SCIA Engineer via the Open API.
-   Loads the analytical model into SCIA's data structure.
-   Triggers the calculation in SCIA Engineer.
-   Initializes the Results API to retrieve analysis results.
-   Extracts and visualizes internal forces and displacements using Python libraries
    (e.g., pandas, matplotlib).

## Trouble shooting

In general, you may encounter troubles running this notebook on a PC with multiple
SCIA Engineer installations. To address the issue, try to set it up in an isolated
sandbox environment or on a virtual machine with just one, clean SCIA Engineer installation.
