# Overview
transit_service_analyst is a python library that provides access to GTFS files as Pandas DataFrames, as well as several functions that should help bootstrap a wide array of service related analysis. 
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
      
* `<gtfs_dir>` The location of the GTFS files. 

* `-s, --service_date` The date in YYYYMMDD format that represents the service the combined GTFS will represent. Each feed in the --gtfs_dir must have at least one service id that includes this date or the program will exit. The idea here is to pick a date that is typical of the service you wish to analyze. For example, we use a non holiday Tuesday in May to represent weekday spring service. Note, the output of this program will only include service for this date. The program must be run independently for each date of interest.  
