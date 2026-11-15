## College Education and Career Stability

<Note - Replace all instructions within "<>" with your content.  Also delete the "<>">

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

The URL for the first data source is https://collegescorecard.ed.gov/data/ .

__Urban Institute__

The second data source is Education Data Portal. The data can be accessed interactively with the Data Explorer and with API. This data gives a more structural insight into the educational institutions that influence the quality of student education such as staffing, expenditures, tuition, and standardized test scores.

The URL for the second data source is https://educationdata.urban.org/data-explorer .

#### <Your additonal data source(s)>

## Design - Data engineering lifecycle details
This project aligns with the data engineering lifecycle.  The lifecycle is the foundation of the book, <u>Fundamentals of Data Engineering</u>, by Joe Ries and Matt Hously.  A screenshot of the lifecycle from the book is shown below.

![Data Engineering Lifecycle](SupplementaryInfo/DataEngineeringLifecycle.png)

This design section describes how this project implements the data engineering lifecycle.

### Architecture and technology choices

The primary technology stack for this project centers on Azure Databricks for scalable compute, data transformation, and SQL analytics. This will be paired with Azure Data Factory (ADF) for pipeline orchestration, automating the data ingestion flow from the Urban Institute and College Scorecard APIs directly into secure Azure storage. The Python programming language will be used.

### Data storage

 For data formats, the raw API responses will initially be stored as JSON (to preserve raw fidelity), and subsequently processed into Parquet/Delta tables or structured CSVs for downstream analytics. For data organization, the project will implement a standard Medallion Architecture across two distinct directories by hosting a container specific to this study. Medallion architecture consists of Bronze, Silver, and Gold layers. The Bronze layer will focus on obtaining the raw data from the API access, the Silver layer will focus on the cleaning and merging of the data, and the Gold layer will focus on creating the queries, reports, and visualization.

### Ingestion

<img width="1008" height="1440" alt="Ingestion Flow (1)" src="https://github.com/user-attachments/assets/12181ce8-ccec-4713-93ab-88f585ed2754" />


### Transformation - Bronze to Silver
<img width="960" height="2400" alt="Transformation Phase Diagram_Bronze to Silver" src="https://github.com/user-attachments/assets/679b1bba-84ea-4db8-b1bc-061bd39017cf" />


### Serving - Silver to Gold
<img width="1634" height="854" alt="Serving Phase Diagram_Silver to Gold" src="https://github.com/user-attachments/assets/4eda9de2-5ebc-40c4-ae4e-cfa7a74ea0c4" />


## Undercurrents
<The data engineering lifecylce identifies several undercurrents.  Identify and document the undercurrents (at least two) that are most relevant to your project.  Explain why these are the most relevant.  Keep in mind that the people accessing the repo may not know about undercurrents, so provide some context.>

Undercurrents are the key concerns or critical areas of attention that underlie the different phases of the Data Engineering Lifecycle whether it is Generation, Ingestion, Storage, Transformation, and Serving (all these sequential phases). Different undercurrents are Security, Data Management, Data Ops, Data Architecture, Data Orchestration, and Software Engineering.  Undercurrents are important as they influence the major underpinnings of data engineering than mere data alone. Things include, but are not limited to data quality for analysis/predictions, how secure is the data, ensuring the data tools and resources fit in well, code deployability, etc. The specific undercurrents for the project are addressed below.

The undercurrents that encompass the project are Data Management, Data Architecture and Software Engineering. As of data management, it is imperative to have clean quality and understandable data as well as understanding of its origins. This will involve cleaning the data of unnecessary data columns or with too many null values. With respect to data architecture, a certain stack design and the decoupling of storage and compute is being done by implementing Azure Delta Lake Storage and harnessing the Databricks server-less clustering. As for software engineering, proper and reproducible code is important, keeping it defect-free, trackable of modifications, and ensuring code is adaptable to different conditions. This project particularly syncs between GitHub and Azure Databricks, where the latter allows for writing code while the former monitors changes exclusively.

## Implementation

### Navigating the repo

### Reproduction steps
<The spirit of this effort is that someone else could start with this repo and reproduce your analysis.  Outline the steps required to do so in this section.  This should include a description of the repo layout to ease navigation.>
