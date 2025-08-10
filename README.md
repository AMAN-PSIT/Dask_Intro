
***

# Car Sales Data Analysis with Dask

This project demonstrates the use of the Dask library in Python to perform exploratory data analysis (EDA) on a car sales dataset. The analysis is conducted within a Jupyter Notebook and leverages Dask's parallel computing capabilities to efficiently handle and process the data.

## Project Overview

The primary goal of this project is to showcase how Dask can be used as a scalable alternative to Pandas for common data analysis tasks. The notebook walks through the process of setting up a Dask cluster, loading data, and performing several analytical operations.

## Dataset

The dataset used in this analysis contains **705,361 records** of car sales transactions.

The data includes the following columns:
*   `Date`: The date of the sale.
*   `Salesperson`: The name of the salesperson.
*   `Customer Name`: The name of the customer.
*   `Car Make`: The manufacturer of the car (e.g., Nissan, Ford).
*   `Car Model`: The model of the car (e.g., Altima, F-150).
*   `Car Year`: The manufacturing year of the car.
*   `Sale Price`: The price at which the car was sold.
*   `Commission Rate`: The commission rate for the sale.
*   `Commission Earned`: The total commission earned from the sale.

## Technologies Used

*   **Python 3.x**
*   **Dask**: For parallel and distributed computing on the dataset.
*   **Dask Distributed**: For setting up a local cluster and using the diagnostic dashboard.
*   **Pandas**: As the underlying data structure for Dask DataFrames.
*   **Jupyter Notebook**: For interactive code execution and analysis.

## Setup and Installation

1.  **Create a Python Environment**: It is recommended to use a virtual environment to manage dependencies.
    ```bash
    python -m venv dask-env
    source dask-env/bin/activate  # On Windows, use `dask-env\Scripts\activate`
    ```

2.  **Install Required Libraries**: Install Dask with its complete set of optional dependencies, along with Pandas and Jupyter.
    ```bash
    pip install "dask[complete]" pandas jupyterlab
    ```

## How to Run the Analysis

1.  Navigate to the project directory in your terminal.
2.  Launch Jupyter Lab:
    ```bash
    jupyter lab
    ```
3.  Open the `Untitled9.ipynb` notebook from the file browser in Jupyter Lab.
4.  Run the cells sequentially to execute the analysis. You can monitor the computation by accessing the Dask Dashboard link printed in the notebook output (e.g., `http://172.28.0.12:8787/status`).

## Summary of Analysis Performed

The `Untitled9.ipynb` notebook performs the following key steps:

1.  **Initialization**: Sets up a `dask.distributed.LocalCluster` to enable parallel processing on the local machine's CPU cores.
2.  **Data Loading**: Reads the car sales data into a Dask DataFrame.
3.  **Data Inspection**:
    *   Displays the first few rows using `.head()` to get a preview of the data.
    *   Shows the schema and data types of each column.
4.  **Data Cleaning & EDA**:
    *   Checks for missing values across all columns using `.isnull().sum()`.
    *   Identifies the number of duplicate records with `.duplicated().sum()`. The analysis found **352,949** duplicate rows.
    *   Calculates descriptive statistics (mean, std, min, max, etc.) for the `Commission Earned` column using `.describe()`.

[1] https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/82872623/cc227b6e-0bc0-42e2-80eb-c04a5d349ea9/Untitled9.ipynb
