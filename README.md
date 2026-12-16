## College Education and Career Stability

## Project Overview 

### Business goal

Higher education still holds as the means of providing essential skills and influencing long-term career success. This holds true even with the advent of changing education models, and alternative options. The goal of the analysis is to understand the correlation of various employment numbers as percentile-based incomes, no. of people employed, etc. As the future workforce is in preparation to shape society, it is crucial for potential college students and employers to have an understanding how different benchmarks are intricately involved in overall prosperity as career choices are made and how the professional/other environments affect or influence them.

The data will answer the following or more questions:

1. Which colleges/universities can help provide quality education?
2. Which majors/careers are strong in different universities?
3. How does career prosperity differ across time?
4. What is the statistical income distribution for different careers?
5. How does socioeconomic standing and family income affect overall net worth or success rate?
6. How can colleges/universities understand various student factors in supporting their education and success?

### Analysis approach


The first two stages will be the data ingestion and data processing. The data ingestion is from the stated sources below. The data preprocessing will be done using Pandas and relevant Python tools to clean up data noise as missing values or N/A.

The analysis approach will likely be within the field of Analytics to establish analysis reports for career and monetary affluence based on historical patterns of university-career decisions and analyze which driving factors affect varying levels of prosperity. Azure Cloud Services and Databricks likely candidates for helping with SQL-based data storage as well as data governance/auditing. PowerBI will be one of the tools for creating reports.

### Data sources 

__College Scorecard__

The first data source is the College Scorecard. The data can be downloaded through the provided zip files split into most recent institution-level data and most recent data by field of study, but also has an API option. This data is more focused on the earnings from the educational options and outcomes. 

The URL for the first data source is [College Scorecard](https://collegescorecard.ed.gov/data/).

__Opportunity Insights__

The second data source is from Opportunity Insights. For this source, data is organized into separate categories that measure intergenerational economic mobility, mapping childhood roots, etc. The data set of particular interest was Longitudinal Estimates of Child and Parent Income by College and Gender Using Alternative College Attendance and Income Definitions (Table 5-1). The URL to access the second data source is [Opportunity Insights](https://opportunityinsights.org/data/https://opportunityinsights.org/data/).

__Urban Institute__

The third data source is Education Data Portal. The data can be accessed interactively with the Data Explorer and with API. This data gives a more structural insight into the educational institutions that influence the quality of student education such as staffing, expenditures, tuition, and standardized test scores. Unlike the College Scorecard source, there is no need to request an API key.

The URL for the third data source is [Urban Institute Data Portal](https://educationdata.urban.org/data-explorer) and contains the API usage instructions.


## Design - Data engineering lifecycle details
This project aligns with the data engineering lifecycle.  The lifecycle is the foundation of the book, <u>Fundamentals of Data Engineering</u>, by Joe Ries and Matt Hously.  A screenshot of the lifecycle from the book is shown below.

![Data Engineering Lifecycle](SupplementaryInfo/DataEngineeringLifecycle.png)

This design section describes how this project implements the data engineering lifecycle.

### Architecture and technology choices

The primary technology stack for this project centers on Databricks for scalable compute, data transformation, and SQL analytics. This will be paired with Databricks catalog/volumes for pipeline orchestration, automating the data ingestion flow from the Urban Institute and College Scorecard APIs, along with Opportunity Insights. The Python programming language will be used within the Databricks notebook.

### Data storage

 For data formats, the raw API responses will initially be stored as JSON (to preserve raw fidelity), and subsequently processed into Parquet/Delta tables or structured CSVs for downstream analytics. For data organization, the project will implement a standard Medallion Architecture across two distinct directories by hosting a container specific to this study. Medallion architecture consists of Bronze, Silver, and Gold layers. The Bronze layer will focus on obtaining the raw data from the API access, the Silver layer will focus on the cleaning and merging of the data, and the Gold layer will focus on creating the queries, reports, and visualization.

### Ingestion

Within the data ingestion phase, all the raw data is being collected from College Scorecard, Opportunity Insights, and Urban Institute Data Portal based on select fields that provide useful textual and numerical data. College Scorecard and Urban Institute Data Portal use APIs while Opportunity Insights is downloaded, and custom Python script has been developed for it. The storage area will be a Volume in a Databricks Unity Catalog. The files will be stored in delta lake/parquet format. Security for the College Scorecard key is also considered as an imperative measure of Data Engineering practices by creating a Databricks secrets.

### Transformation - Bronze to Silver

In this phase, the data is going to be cleaned up of columns that have excessive or all null values and/or rows with null values that won't contribute effectively to the rest of the data entries through a separate Python script. The columns are also renamed so they are reader-friendly than just a myraid of abbreviations and underscores. Likewise the data is stored in a delta/parquet format.

### Serving - Silver to Gold

In this phase, a new Python script will join the datasets based on mutual attributes to build a singular cohesive data set that can be seamlessly used for PowerBI analysis than requiring separate data sets.

<img width="960" height="540" alt="Architectural Diagram" src="https://github.com/user-attachments/assets/cc49d0fc-449c-45c4-90b8-36f3d974ec2a" />


## Undercurrents


Undercurrents are the key concerns or critical areas of attention that underlie the different phases of the Data Engineering Lifecycle whether it is Generation, Ingestion, Storage, Transformation, and Serving (all these sequential phases). Different undercurrents are Security, Data Management, Data Ops, Data Architecture, Data Orchestration, and Software Engineering.  Undercurrents are important as they influence the major underpinnings of data engineering than mere data alone. Things include, but are not limited to data quality for analysis/predictions, how secure is the data, ensuring the data tools and resources fit in well, code deployability, etc. The specific undercurrents for the project are addressed below.

The undercurrents that encompass the project are Data Management, Data Architecture and Software Engineering. As of data management, it is imperative to have clean quality and understandable data as well as understanding of its origins. This will involve cleaning the data of unnecessary data columns or with too many null values. With respect to data architecture, a certain stack design and the decoupling of storage and compute is being done by implementing Azure Delta Lake Storage and harnessing the Databricks server-less clustering. As for software engineering, proper and reproducible code is important, keeping it defect-free, trackable of modifications, and ensuring code is adaptable to different conditions. This project particularly syncs between GitHub and Azure Databricks, where the latter allows for writing code while the former monitors changes exclusively.

## Implementation

### Navigating the repo

To go about the git repo, the three different phases are structured as IngestToBronze, BronzeToSilver, and SilverToGold within the src directory that appears upon cloning. Within the directory, the subdirectories are named after those phases. The subdirectories consist of the scripts responsible for collection, transformation, and serving. Along with the scripts that perform their specific functions and produce the data in a delta/parquet formatting, the exploratory analysis files are stored in it to measure the accuracy of scanning the Spark dataframes of Delta lake parquets and verifying suitability for analysis.

### Reproduction steps
<The spirit of this effort is that someone else could start with this repo and reproduce your analysis.  Outline the steps required to do so in this section.  This should include a description of the repo layout to ease navigation.>

To reproduce this work, based on changes that happened midway through this project, Databricks can go about the bulk of producing analysis-rich educational data in response to the business questions. Everything is very much prepared. To go about this:

1. Create a Unity Catalog and Volume, both with preferred names. In this case fall2026 and studenteducationproject.

# Ingestion

1. Request the API key for College Scorecard.
2. The ingestion script is already prepared (will iterate in other sections too), but the location variables have to be setup correctly and the data to be manually downloaded is the Opportunity Insights Data Set, by going to the one with the name: Longitudinal Estimates of Child and Parent Income by College and Gender Using Alternative College Attendance and Income Definitions.
3. Before running all the cells in sequential order, locate the second-to-last cell where you designate the scope name, the name of the key, and the string value holding the API key.
   - Note: The Opportunity Insights data will be the fastest to ingest unlike the API setup seen for other data sets
4. Run all the cells except the last two, see the delta lake files are loaded into the volume.

The groundwork is laid out.

# Transformation

1. The transformation cells are also ready.
2. The expected prerequisities will be loading the Spark dataframe from the **Ingestion** path, removing columns that have all null values and/or removing rows with null values.
3. The last step for each data set is renaming the columns in a human-readable nomenclature with the names already preconfigured.
4. The file should be loaded into a directory with the ending as _transformed containing the delta lake files.

The data is now more cleaned up.

# Gold

1. This script being prepared too, the individual datasets are first loaded from the transformation phase.
2. The College Scorecard and Opportunity Insights data are joined, followed by the Urban Institute Data Portal, all of which will be joined by School Name.
3. The dataset from the second to last step should save in the directory combined_data_gold.
4. A table is created at the end to recreate the saved content into a table to be able to load into PowerBI.
5. Create the visualizations as desired. A sample is provided in SilverToGold.
