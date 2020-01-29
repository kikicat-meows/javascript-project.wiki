## Background

This project aims to present the data on crime rates published by Uniform Crime Reporting Statistics (UCR) in a visualized manner. By allowing users to select their data years on a sliding scale, one can also quickly identify the change in trends in crime rate over the past few decades. 

## Functionality & MVP

With the rendered webpage, users will be able to:

* [x] See a rendered choropleth map of the US by states, colored by the severity of the crime rate
* [x] Select the different years through a sliding scale and see the colors change accordingly (based on crime rate)
* [x] Select different categories of crime: Violent (Murder, Rape, Robbery, Aggravated Assault); Property (Burglary, Larceny-theft, Motor vehicle)

In addition, the project will include:
* [ ] a production README

## Wireframes
[Imgur](https://imgur.com/ydpOXg8)


## Architecture & Technologies

The project will be implemented with the following technologies:
* JavaScript
* D3
* GeoJSON
* CSS


## Implementation Timeline:

**Day 1**: Write a basic entry file and bare bones of necessary script. Research on understanding D3 and Papa Parse in order to decide the correct format of CSV to use.

**Day 2**: Setup backend data tables and test the ability to grab the correct data from correct year and map with D3.

**Day 3**: Add more yearly data - ensure radio button selection works without jQuery code (then remove jQuery completely). Play around with dropdown design to see if it's better graphics.

**Day 4**: Complete the remaining tables and design functionality and styling of page rendered. Push to Heroku without errors.


## Bonus Features:

* [ ] Adding a different color theme for each type of crime rate (or at least different between Violent / Property), whatever looks best from a display perspective.
* [ ] Expand data set to start from 1960; tweak year slider accordingly.
* [ ] Finding more relevant data using states and also select to have it rendered on the map.
* [ ] Experiment with D3 to see if it's possible to render two types of color and compare side by side perhaps to find correlations.
