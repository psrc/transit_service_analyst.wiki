# Overview
transit_service_analyst is a python library that provides access to GTFS files as Pandas DataFrames, as well as several functions that should help bootstrap a wide array of service related analysis.   

The GTFS specification does not have an explicit way to identify unique service by route. The transit_service_analyst package handles this by finding all unique stop sequences by route and labels each using the first trip_id with the unique sequence as a representative trip_id. This relationship is mainatined using a dictionary structure, which can be be accessed using the For each representative trip_id (key), a list of other trips (values) with the same stop sequence is available using the    
## Installation
Enter the following in a command prompt:  
`pip install -i https://test.pypi.org/simple/ transit-service-analyst==0.1.0`  
This will install transit_service_analyst in your current python environment. You can visit the PyPI page here:  
https://test.pypi.org/project/transit-service-analyst/0.1.0/
## Usage:
Import:   
`import transit_service_analyst as tsa`  

Tool Access:   
The entry point to the transit_service_analyst library is through the load_gtfs command:    
`tsa.load_gtfs(<gtfs_dir>, <service_date>, <start_minute>, <end_minute>)`     
      
* `<gtfs_dir>` String. The location of the GTFS files. 

* `<service_date>` Integer. The date in YYYYMMDD format that represents the service date of interest. The idea here is to pick a date that is typical of the service you wish to analyze. For example, we use a non holiday Tuesday in May to represent weekday spring service.   

* `<start_minute>` Integer. The first minute of the first hour for which service will be represented.    

* `<end_minute>` Integer. The last minute for which service will be represented. Note- many transit agencies schedule trips after midnight as occuring on the following day. For example, a trip leaving at 1:00 AM will have a departure time of 25:00:00. 

Example:  
`service_tool = tsa.load_gtfs('c:/gtfs_folder', 20210914, 0, 1680)`


  
