### Cricket Data Analysis with PySpark

This repository contains a PySpark project for analyzing cricket data up to the 2017 season. The project uses PySpark for data processing and analysis, along with Matplotlib and Seaborn for data visualization. The data is read from CSV files stored in an S3 bucket.

-----

### Features 🏏

  * **Data Ingestion**: Reads data from five different CSV files: `Ball_By_Ball.csv`, `Match.csv`, `Player.csv`, `Player_match.csv`, and `Team.csv`.
  * **Data Processing**:
      * Cleans and preprocesses dataframes using PySpark's DataFrame API.
      * Calculates running totals and conditional columns.
      * Normalizes player names and handles missing values.
      * Categorizes data, such as classifying players as "Veteran" and matches into win margin categories.
  * **SQL Queries**: Executes complex SQL queries on the dataframes using Spark SQL to answer specific cricket-related questions, such as:
      * Identifying top-scoring batsmen per season.
      * Finding the most economical bowlers in the powerplay overs.
      * Analyzing the impact of the toss on match outcomes.
  * **Data Visualization**: Generates various plots using Matplotlib and Seaborn to visualize the insights from the data, including:
      * Average scores by venue.
      * Most frequent dismissal types.
      * Team performance after winning the toss.

-----

### Requirements

To run this project, you'll need a Spark environment and the following Python libraries:

  * **PySpark**: For data processing.
  * **Pandas**: For converting Spark DataFrames to Pandas DataFrames for plotting.
  * **Matplotlib**: For generating plots.
  * **Seaborn**: For enhanced data visualization.

You can install the required libraries using `pip`:

```bash
pip install pyspark pandas matplotlib seaborn
```

-----

### How to Run 🚀

1.  **Set up Spark**: Ensure you have a working Spark environment. This can be a local setup or a cluster.
2.  **Access Data**: The code is configured to read data from an S3 bucket. Make sure your Spark environment has the necessary permissions to access `s3://cricket-data-till-2017/`.
3.  **Clone the Repository**:
    ```bash
    git clone https://github.com/your-username/your-repository-name.git
    cd your-repository-name
    ```
4.  **Run the Script**:
    ```bash
    spark-submit main.py
    ```
    This command will execute the PySpark script, perform the data analysis, and display the resulting plots.

-----

### File Descriptions 📁

  * `main.py`: The main Python script that contains all the PySpark code for data loading, processing, analysis, and visualization.
  * `README.md`: This file, providing an overview of the project.

-----

### Code Highlights

The script demonstrates several key PySpark functionalities:

  * **Schema Definition**: Explicitly defining `StructType` schemas for each DataFrame to ensure data integrity and type safety.
  * **DataFrame API**: Using functions like `filter`, `groupBy`, `agg`, `withColumn`, and `na.fill` for efficient data manipulation.
  * **Window Functions**: Employing `Window.partitionBy` and `sum().over()` to calculate running totals, which is useful for time-series analysis.
  * **Spark SQL**: Creating temporary views with `createOrReplaceTempView` and running SQL queries for complex aggregations and joins.

-----

### Screenshots of Visualizations

-----

### Contribution

Feel free to fork this repository, add new analyses, or improve the visualizations. Pull requests are welcome\!

-----

### License

This project is open-sourced under the MIT license.