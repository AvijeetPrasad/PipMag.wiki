This guide will walk you through how to filter and analyze the SST observations data frame. 

Follow the steps below to get started:

1. **Import the necessary module:** You will need to import the `selector_utils.py` module from the `pipmag` package. This module contains the functions necessary for viewing the query.

2. **Ensure the necessary data is downloaded:** In order to run the notebook, you need the SST observations database file `../data/la_palma_obs_data.csv`. If you do not have this, see [Creating-the-SST-Observations-Database](./Creating-the-SST-Observations-Database) for information on how to generate this. 

Now that you have checked that you have the modules and SST observations database, you can filter the observations:

1. **Open the Jupyter notebook:** Navigate to the `notebooks` directory in the project repository and open the `la_palma_query.ipynb` notebook.

2. **Load the database:** In the notebook, load the `la_palma_obs_data.csv` file from the `data` directory. 

3. **Run the IPython widget:** Run the block in the notebook containing the IPython widget. 

4. **Filtering and Displaying Data:** 

- Instruments [CRISP, CHROMIS, IRIS]: Default is none selected. Select one (or more instruments by holding shift). 
- Start date/End date [MM:DD:YYYY]: Default is first and last observation in the SST observations data frame. Write the date manually or select using the calendar widget to the right in the box. 
- Start time/End time [HH:MM]: Default is 00:00 and 23:00. Write the time manually. 
- Polarimetry [All, True, False]: Default is All. Select True to only include polarimetric observations and False to only include spectroscopic observations. 

Update targets with "Search Targets" and select one or more targets (by holding shift). Then click "Display Data" to display the filtered data frame based on your selections. 

5. **Save the new data frame:** If you are happy with the selections, save the data frame by clicking "Save Data". The resulting data frame will be saved as a CSV file in the `data` directory of the project repository. This CSV file forms the filtered SST observations database for the observations fitting your criteria. 

With these steps, you've successfully created a filtered SST observations database and are ready to explore the quicklook movies of the observations!

1. **Load the database:** In the notebook, load the `la_palma_obs_query.csv` file from the `data` directory. 

2. **Run the IPython widget:** Run the next block in the notebook containing the IPython widget. 

3. **Select which observations you would like:** Load the filtered data frame and choose observations based on the quicklooks. 

If you encounter any issues during the database creation process, feel free to raise an issue on the project's GitHub page. We are here to help!