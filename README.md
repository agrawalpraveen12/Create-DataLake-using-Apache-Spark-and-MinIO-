# Local Data Lakehouse Project

## Project Overview

This project sets up a local data lakehouse environment using Docker. It combines the flexibility of a data lake (object storage) with the robust processing capabilities of a data warehouse. This setup is ideal for personal learning, proof-of-concept projects, and developing data pipelines locally without incurring cloud costs.

## Project Goal

The primary goal of this project is to create a fully functional, self-contained data lake on a local machine.

## Technologies Used

* **Docker**: For containerizing and managing all services. This ensures a consistent and isolated environment.
* **MinIO**: An open-source, S3-compatible object storage server. This serves as the **Data Lake** layer for storing raw and processed data.
* **Apache Spark (PySpark)**: A powerful unified analytics engine for large-scale data processing. It is used for ETL (Extract, Transform, Load) tasks and data analytics.
* **Jupyter Notebook**: An interactive development environment for writing and running Spark code.

## Local Setup

### Prerequisites
* [Docker](https://www.docker.com/get-started) installed on your machine.

### Instructions

1.  **Clone the Repository**:
    ```bash
    git clone <repository_url>
    cd lakehouse-project
    ```

2.  **Start the Services**:
    The project uses a `docker-compose.yml` file to define and run the services. Start all containers in detached mode:
    ```bash
    docker-compose up -d
    ```

3.  **Access the Services**:
    Once the services are running, you can access them via your web browser:
    * **Jupyter Notebook**: `http://localhost:8888`
        * The default password/token is `password`.

    * **MinIO Console**: `http://localhost:9001`
        * **Username**: `minioadmin`
        * **Password**: `minioadmin`

## Project Structure

* `docker-compose.yml`: Defines the Docker services (MinIO and Jupyter-Spark).
* `minio/data`: This directory is mounted as a volume for MinIO. It's where all the data for your data lake is persisted.
* `notebooks/`: This directory is mounted as a volume for Jupyter. It's where you should save all your `.ipynb` notebooks.

## Usage

1.  **Create a Bucket in MinIO**:
    * Navigate to the MinIO console (`http://localhost:9001`).
    * Log in with the credentials provided above.
    * Click on **`Create Bucket`** and name it `datalake`. This bucket will be your primary storage location.

2.  **Upload Data**:
    * Upload your raw data files (e.g., `students.csv`) directly to the `datalake` bucket using the MinIO console's `Upload` button.

3.  **Process Data in Jupyter**:
    * Open a new notebook in Jupyter (`http://localhost:8888`).
    * Use PySpark to connect to your MinIO data lake and load the data for processing.
    * The notebook will contain code to configure Spark to read and write data from the `s3a://datalake` location.

## Key Accomplishments

* Successfully deployed a local data lake using MinIO.
* Established a functional connection between a Spark session and the MinIO object storage.
* Loaded data from the data lake into a Spark DataFrame for analysis.

---

### **Author**

_Praveen Agarwal_  
