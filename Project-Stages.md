# Project Stages

* Ability to download and retrieve ADS-B data

  * Function to interact with API of selected data service (most likely ADS-B Radar)

  * Function to filter results that are unwanted/unneeded

  * Create working database for data storage

    * sqllite3 python library?

    * What file format database?

  * Function to add selected data from selected results to table in storage database

* Analyzing the data

  * Determine whether flight is departing or arriving

  * Determine origin/dest airport

  * Determine departure/approach procedure aircraft is flying (this one could be a doozy)

* Visualizing the data

  * Determine best method of visualizing data

    * Convert tracks to KML data?

  * Visualizations to perform

    * N90 airspace in each operational configuration

    * N90 airspace on a given day

    * Heat map of flight paths in N90 airspace

    * Heat map of flight paths for each airport

    * Times airports spend in each configuration

    * Analyze how each ops configuration affects capacity and/or delays