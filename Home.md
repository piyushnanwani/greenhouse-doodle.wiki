
# Greenhouse doodle

> Visual analytics of greenhouse emissions. 

<p align="center" >
<img src="https://github.com/piyushnanwani/greenhouse-doodle/blob/main/src/assets/output.gif" width="700px">

</p>

## Why I made greenhouse doodle ?


This project was created as part of the interview process at [Blue Sky Analytics](https://github.com/blueskyanalytics)

Greenhouse gas emissions have been increasing significantly. This project can be used to analyze how the countries have been polluting the air in the last couple of years. 

This project has 2 data visualization tools : a line chart and a map. Line chart can be used to analyse the emission (in kilotons) vs year. And the map colors all the countries according to their emissions in a particular year.


## Installation


clone [repo](https://github.com/piyushnanwani/greenhouse-doodle) and install using -

	npm install

## Run on local

	npm run start

## Build project

	npm run build
	


## Project structure
This project uses React JS to visualize historical data. The following image explains the UI design: 
<p align="center" >
[[design-layout.png]]
</p>

Historical data of greenhouse emissions was downloaded from [Kaggle](https://www.kaggle.com/unitednations/international-greenhouse-gas-emissions). Then its preprocessing was done. This included cleaning the data, renaming headers, etc.
 The following image explains the complete overview of the project:
<p align="center" >
[[logic-data-layer-view.png]]
</p>

This project has 2 main parts: 
1. [Data cleaning](https://github.com/piyushnanwani/greenhouse-doodle/wiki/Data-Preprocessing)
2. Data visualization ( [Part 1](https://github.com/piyushnanwani/greenhouse-doodle/wiki/Data-Visualisation-with-Line-Chart) & [Part 2](https://github.com/piyushnanwani/greenhouse-doodle/wiki/Data-Visualisation-with-SVG-World-Map) )
