Cricket Data Analysis with PySpark
This project analyzes  cricket data using PySpark and visualizes insights using Matplotlib and Seaborn.
Project Structure
* main.py : The main Python script that loads data, performs transformations, and executes analytical queries.
Datasets Used (S3 Buckets)
1. Ball_By_Ball.csv
2. Match.csv
3. Player.csv
4. Player_match.csv
5. Team.csv
Key Features
Data Processing
* Loads structured cricket data using defined StructType schemas.
* Cleans data (handles nulls, formats strings, filters invalid deliveries).
* Enriches data with calculated columns (e.g., veteran status, batting style, win margin category).
Analytical Queries (Spark SQL)
* Top Scoring Batsmen per Season
* Economical Bowlers in Powerplay Overs
* Toss Impact on Match Outcomes
* Average Runs in Winning Matches (per Batsman)
* Venue-wise Average and Highest Scores
* Dismissal Type Frequencies
* Team Toss Win Performance
Visualizations
* Bar plots of economical bowlers, toss impacts, and top scorers.
* Distribution of scores by venue.
* Frequency of dismissal types.
* Team performance after winning toss.
Technologies Used
* Python 3.x
* Apache Spark (PySpark)
* Matplotlib
* Seaborn
How to Run
1. Ensure you have Spark installed and configured.
2. Install Python dependencies:
3. pip install pyspark matplotlib seaborn pandas
4. Update S3 paths in main.py if needed.
5. Run the script:
6. spark-submit main.py
Visualization Samples
* Most Economical Bowlers in Powerplay
* Impact of Toss on Match Outcomes
* Venue-wise Average Scores
* Dismissal Type Frequencies
* Team Performance After Winning Toss
Notes
* Ensure AWS S3 bucket access permissions are configured.
* Running on large datasets is recommended on distributed Spark clusters.


