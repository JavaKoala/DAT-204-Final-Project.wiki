# 1.0  Data (Dataset or Web page) 
### 1.1	What data are you planning to use?
The data that will be used is the Port Authority Monthly On Time Performance by Route data provided by data.gov here
https://catalog.data.gov/dataset/port-authority-monthly-on-time-performance-by-route

### 1.2	How did you obtain your data (or do you plan to scrape or retrieve via API?)
For this project the data will be downloaded and included in the project. The data could be downloaded directly from data.gov in the application, but since the application can be run in a Docker container it makes more sense to bundle everything together.

### 1.3	How many columns exist in your dataset and what are the column names (either before or after cleaning)?
There are 10 columns in the dataset.

### 1.4	How many rows are there in your dataset?
There are 16236 rows in the dataset.

# 2.0  Data Source 
### 2.1	Where did you find your dataset, and/or from what website will you scrape or retrieve data with an API?
The datasource is available for download from data.gov here https://catalog.data.gov/dataset/port-authority-monthly-on-time-performance-by-route

### 2.2	Why did you select this data source, and what were your alternatives?
This data source seemed to be a good fit for a final project. It has well defined continuous and categorical variables, enough data to have statistical significance, but not too many to be difficult to work with. Most importantly it is something that is relatable.

# 3.0  Data Condition
### 3.1	Is your dataset in immediately usable condition, or must you define a data preparation pipeline to prepare the data for analysis?  Please describe, including all cleaning and other prep that must be done.
The dataset is in a usable condition.
### 3.2	If you will prepare the data outside R, please state the environment/cleaning tool(s) you will use.
No outside data preparation is required

# 4.0  Software Tool(s) 
### 4.1	If not R Studio, what IDE will you use?
RStudio will be used to develop this application

### 4.2	List the R packages or auxiliary programs you will use. Describe any other software you will need.
This project with primarily use 4 software packages:
1. Shiny - Shiny is a web application framework for R. It will be for the web application portion of the application. https://shiny.rstudio.com/
2. Tidyverse - The readr packed will be used for importing the csv, dplyr will be used for transforming the data, and ggplot2 will be used for plotting the data https://www.tidyverse.org/
3. Testthat - Testing library https://testthat.r-lib.org/
4. Docker - Used for containerizing the application https://www.docker.com/ 

# 5.0  Data Exploration Plan   
### 5.1	Have you identified a hyposthesis; are there any questions you would like your data to answer?
Initially there were several questions to answer wit this project
1. What is the normal on time percentage for a route?
2. How do the different data collection mechanisms compare?
3. How do light rail and bus compare in terms of on time percentage?
 
### 5.2	How do you plan to explore your data?  Please list the steps you plan to take, even if you may modify them during the exploration phase.
The initial data exploration steps are
1. Plot each route's on time percentage by month
2. Plot each routes on time percent by data source
3. Group the bus and light rail on time percentages together and plot them over time

# 6.0  Objective
### 6.1	What do you hope to achieve by undertaking this project?
In terms of the data analysis the questions to be answered are:
 - What is a route's current on time percent?
 - What factors drive a route's on time percent?
 - How is the on time percentage changing over time?
In terms of the project:
 - Gain an understanding of how web applications in R work
 - Learn how to create containers for R applications
 - Learn how to implement a testing framework and write tests in R

### 6.2	Do you have any specific goals?
The goal of this project is to construct something that someone would want to use. Hopefully something easily deployed and interactive.

# 7.0  Audience 
### 7.1	You should select your "target audience" for the final presentation you will make to the class after your exploration is complete.  Be specific, including describing the special interest your "audience" has in the topic and the power they have to influence your objective and the outcome.
The target audience is the public using the Port Authority public transportation. The latest on time percent is included so a rider can look up their route and see how likely they are to be on time.

# 8.0  Outcome
### 8.1	What would you like your "audience" to do as a result of viewing your presentation? Be specific about any action you intend to incite. 
For the public transportation riding public viewing this application the action that I would like for them to take is to be patient. The buses are only around 70% on time and the light rail not much better.