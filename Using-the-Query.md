Using the Query Class for Data Filtering

This guide will walk you through how to use the Query class to filter and analyze astronomical observation data. The Query class is designed to make data querying and filtering from a DataFrame easy and interactive.
Follow the steps below to get started:


1. **Import the necessary module:** You will need to import the `selector_utils.py` module from the `pipmag` package. This module contains the functions necessary for viewing the query.

2. **Ensure the necessary data is downloaded:** In order to run the notebook, you need the SST observations database file `../data/la_palma_obs_data.csv`. If you do not have this, see [Creating-the-SST-Observations-Database](./Creating-the-SST-Observations-Database) for information on how to generate this. 

3. **Run the notebook:** This will read the SST observations data frame and visualize the query. 

4. **Filtering and Displaying Data:** 

- Instruments [CRISP, CHROMIS, IRIS]: Default is none selected. Select one (or more instruments by holding shift). 
- Start date/End date [MM:DD:YYYY]: Default is first and last observation in the SST observations data frame. Write the date manually or select using the calendar widget to the right in the box. 
- Start time/End time [HH:MM]: Default is 00:00 and 23:00. Write the time manually. 
- Polarimetry [All, True, False]: Default is All. Select True to only include polarimetric observations and False to only include spectroscopic observations. 

Update targets with "Search Targets" and select one or more targets (by holding shift). Then click "Display Data" to display the filtered data frame based on your selections. 

5. **Save the new data frame:** If you are happy with the selections, save the data frame by clicking "Save Data". The resulting data frame will be saved as a CSV file in the `data` directory of the project repository. This CSV file forms the filtered SST observations database for the observations fitting your criteria. 

6. **Select which observations you would like:** Load the filtered data frame and choose observations based on the quicklooks. 