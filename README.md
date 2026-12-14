# IC-4302 — Databases II

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?style=plastic&logo=openjdk&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=plastic&logo=postgresql&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=plastic&logo=python&logoColor=white">
  <a href="LICENSE"><img alt="License GPL-3.0" src="https://img.shields.io/github/license/tonys183/IC-4302-BDII-Proyectos?style=plastic&label=License&logo=opensourceinitiative&logoColor=white"></a>
</p>

<p align="center">
  <a href="#project-i-web-application-to-support-smes">Project I</a> · <a href="#project-ii-movie-rental-data-replication-and-analysis">Project II</a> · <a href="#project-iii-data-integration-and-analysis-with-sparksql">Project III</a>
</p>

Projects from the Databases II course (IC-4302), focused on developing database applications, replication and business intelligence, and processing data for analysis.

## Project I (Web application to support SMEs)

The project was to develop a web application to support the commercial activity of a venture or a small or medium-sized enterprise in the context of the difficulties caused by the COVID-19 pandemic. The proposal had to provide authenticated access, manage catalog and transaction information, and generate parameterized reports to look up data relevant to business operations.

The work included designing a normalized relational database and connecting it to a Java application using Oracle in the cloud. The solution had to be organized in layers and use PL/SQL packages, procedures, and functions to make changes and run queries. It also included an audit log implemented with triggers to keep a record of certain changes and make the information easier to track.

## Project II (Movie rental data replication and analysis)

The project was to build a business intelligence environment from a movie rental database. Alongside managing operations such as registering customers, rentals, and returns, it was necessary to configure logical replication in PostgreSQL to keep a secondary instance up to date and separate transactional work from data analysis.

The proposal included a data mart with a star schema to study rental counts and revenue from different perspectives, such as movies, categories, actors, dates, locations, and branches. Tableau dashboards had to be built from this model to explore trends and compare results in support of decision-making. The work also included controlling access through roles and documenting how the analytical model was populated and how the replica was configured.

## Project III (Data integration and analysis with SparkSQL)

The project was to extract, transform, and integrate crime data from the Judicial Investigation Agency (OIJ) with socioeconomic indicators from the National Institute of Statistics and Censuses (INEC). The objective was to prepare information from different sources to analyze the distribution of crime in Costa Rica and explore its relationship with indicators such as the employment rate.

Processing had to be done with SparkSQL in Python and include cleaning and standardizing district names, identifying unmatched records, and integrating both datasets. The cleaned data would be stored in PostgreSQL, and the analysis would be presented in a Jupyter notebook with statistics and visualizations by district, crime type, day of the week, and victims' sex, along with interpretations and conclusions about the results.
