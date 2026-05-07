# Climate Change Perception - Power BI Business Intelligence Project

## Project Overview
This project was developed as my **Final Assignment** for the Data Visualization & Business Intelligence module. The goal was to transform complex academic survey data into an interactive, easy-to-understand dashboard that explores public attitudes toward climate change and energy across Europe.

The analysis is based on the **European Social Survey (ESS) Round 8**, focusing on how different populations perceive environmental risks and their willingness to adopt sustainable energy solutions.

## How to run
To run the Power BI report locally, please update the Data Source settings to point to the CSV files in the `/Data` folder.

## Technical Workflow (What I did)
As a student at the beginning of my Data journey, I managed the entire BI pipeline:

* **Data Cleaning & Transformation**: Using **Power Query**, I processed raw CSV and Excel files. I handled missing values (converting specific academic codes like 55, 66, 77 into readable formats) and standardized geographic data.
* **Data Modeling**: I created a relational model connecting the main survey responses (`Climate Data Clean.csv`) with variable mapping files (`variables.csv`) to ensure every chart displayed clear, human-readable labels.
* **DAX & KPIs**: I implemented basic DAX measures to calculate average concern levels and support for renewable energy sources.
* **Interactive Design**: I designed the layout focusing on usability, allowing users to filter results by country and demographic indicators.

## Repository Structure
To keep the project organized, I structured the files as follows:
* `/Data`: Contains the datasets used (`Climate Data Clean.csv`, `ESS Round 8 Data.csv`, `variables.csv`).
* `/Reports`: Contains the `.pbix` Power BI file.
* `/Documentation`: Includes the official technical documentation (`ESS Documentation.pdf`) and the project brief (`Final Assignment.pdf`).

## Key Insights Captured
* **Geographic Variation**: Visualizing which European countries show the highest levels of climate anxiety.
* **Energy Preferences**: Analyzing public support for different energy sources (Nuclear vs. Renewables).
* **Personal Responsibility**: Mapping the correlation between individual beliefs and the perceived personal duty to reduce climate change.

## Learning Outcomes
This project allowed me to practice:
1.  Handling large-scale, professional datasets.
2.  The importance of "cleaning data before visualizing" (Power Query).
3.  Translating complex metadata into actionable visual stories.
