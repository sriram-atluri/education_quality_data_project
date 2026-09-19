# <College Education and Career Stability>

<Note - Replace all instructions within "<>" with your content.  Also delete the "<>">

## Project Overview 

### Business goal

Higher education still holds as the means of providing essential skills and influencing long-term career success. This holds true even with the advent of changing education models, and alternative options. The goal of the analysis is to understand the correlation of various employment numbers as percentile-based incomes, no. of people employed, etc. As the future workforce is in preparation to shape society, it is crucial for potential college students and employers to have an understanding how different benchmarks are intricately involved in overall prosperity as career choices are made and how the professional/other environments affect or influence them.

The data will answer the following or more questions:

1. Which colleges/universities have a better overall standing in providing good education?
2. Which majors are strong in different universities?
3. How does career prosperity differ across life stages and other human factors?
4. What is the statistical income distribution for different careers?

### Analysis approach


The first two stages will be the data ingestion and data processing. The data ingestion is from the stated sources below. The data preprocessing will be done using Pandas and relevant Python tools to clean up data noise as missing values or N/A.

The analysis approach will likely be within the field of Machine Learning to establish predictions based on career and monetary affluence based on historical patterns of university-career decisions and analyze which driving factors affect varying levels of prosperity.

### Data sources
<You need at least two data sources.  Ideally, all data sources can be accessed via an API or other automated means so that the ingestion can be fully automated.  At least one data source should be ‘dynamic’ where it is regularly refreshed with new data that needs to be ingested periodically.> 

College Major Career Analytics

The first data source is the College Major Career Analytics data set from Kaggle which is updated monthly. This data set is in the CSV format and consists of 72 columns. This data source is about 126.34 MB in size. 

The URL is https://www.kaggle.com/datasets/srisyra02/college-major-career-analytics-dataset .

College Scorecard

The second data source is the College Scorecard. The data can be downloaded through the provided zip files split into most recent institution-level data and most recent data by field of study.

The URL for the second data source is https://collegescorecard.ed.gov/data/ .

#### <Your additonal data source(s)>

International Labour Organization

The third data source is from International Labour Organization as documented from a discussion post. Although not linked to colleges and earnings, this was chosen to reflect the employment numbers across different age, gender, education, etc to represent an overall picture of career stability. This can be accessed through API calls or CSV downloads.

https://ilostat.ilo.org/

## Design - Data engineering lifecycle details
This project aligns with the data engineering lifecycle.  The lifecycle is the foundation of the book, <u>Fundamentals of Data Engineering</u>, by Joe Ries and Matt Hously.  A screenshot of the lifecycle from the book is shown below.

![Data Engineering Lifecycle](SupplementaryInfo/DataEngineeringLifecycle.png)

This design section describes how this project implements the data engineering lifecycle.

### Architecture and technology choices
<The default expectation is that you will use a lakehouse architectural approach for this project.  In most cases, the medallion architecture pattern will further clarify the data states and how the data is processed.  If your approach aligns with these expectations, simply stating that here will provide enough context for most readers (along with the details below).  If you are considering a different approach, then more elaboration is required (along with discussion with your instructor) >

### Data storage
<What is your data storage organization?  What file format(s) are you using?  What are the important considerations for storage in your solution?>

### Ingestion
<Design documentation for ingestion goes here.  Where does the data come from?  How is it ingested?  Where is it stored (be specific)?>

### Transformation - Bronze to Silver
<Design documentation for transformation goes here.  What steps are required to transform the data from its original form? Where is it stored (be specific)?  Note - a transformation to an efficient data storage format such as delta lake is expected.>

### Serving - Silver to Gold
<Design documentation for serving goes here.  What steps are required to transform the initial transformation into a format optimal for your analysis approach? Where is it stored (be specific)?  >

## Undercurrents
<The data engineering lifecylce identifies several undercurrents.  Identify and document the undercurrents (at least two) that are most relevant to your project.  Explain why these are the most relevant.  Keep in mind that the people accessing the repo may not know about undercurrents, so provide some context.>

## Implementation

### Navigating the repo

### Reproduction steps
<The spirit of this effort is that someone else could start with this repo and reproduce your analysis.  Outline the steps required to do so in this section.  This should include a description of the repo layout to ease navigation.>
