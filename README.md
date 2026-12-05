# Accessibility of Too Good To Go vendors to low-income housing in New York City

This study aims to assess how accessible Too Good To Go restaurants are to buildings with affordable housing units in New York City,
under the assumption that those in low-income housing likely experience food insecurity - a more widespread problem in NYC compared to the national average.

To run the code, run the following in a terminal:

`git clone https://github.com/Sumiwashere/GG4257_IRP.git`

Inside GG4257_IRP (this keeps the notebooks and data together and preserves file paths), open [IRP.ipynb](IRP.ipynb) in Jupyter Lab and run the entire notebook. Loading the walking graphs from osmnx might take a while.
This study uses the two following data sources:
*	Buildings with affordable housing units, taken from the NYC Open Data [Affordable Housing Production by Building](https://data.cityofnewyork.us/Housing-Development/Affordable-Housing-Production-by-Building/hg8x-zxpr/about_data) dataset.
*	Too Good To Go vendors available on the app in NYC, taken from an [open-source client](https://github.com/ahivert/tgtg-python) for the TGTG API.

If you have an existing TGTG account, or wish to make one, you will then have the option of running [access_TGTG.ipynb](access_TGTG.ipynb), which contains the code to
access the API and fetch TGTG vendor data by specified location. Otherwise, this data has already been collected and contained in
[tgtg_nyc_stores.csv](tgtg_nyc_stores.csv). It contains the ID, name, coordinates, and number of items of each store within a given radius at spaced-out
points in across each borough.

As for the housing data, the most useful data included in this dataset was the borough of the housing units, the latitude and longitude, and number of units for residents of varying degrees of low income. 
The housing data was narrowed down to units for people with very low and extremely low income to focus on residents who would be most in need of affordable food options.

Read [IRP_report.ipynb](IRP_report.ipynb) to learn about the results, discussion, and conclusions of this study. The figures folder contains all plots and maps,
and the borough_results folder contains the numerical outputs of the accessibility measure tests for each borough. 
