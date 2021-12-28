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
`tsa.load_gtfs(<gtfs_dir>, <service_date>, <start_minute>, <end_minute>)`   
Access to the library is 
 is a command line tool to combine multiple gtfs feeds into a single feed/dataset. The main purpose of combine_gtfs_tools is to be able work from one GTFS feed when performing transit service analysis for a particular geographic location. The Puget Sound region, for example, has 7 different transit agencies and each publish their own GTFS feed. We (PSRC) use GTFS for lots of analytical, mapping and network modeling applications. For example, we may need to find all the transit stops in the region that have frequent service and then determine the population or number of jobs within a certain distance from those stops. We often rely on other python packages to do this work, but starting from one unified GTFS feed for the region makes this process a lot easier.   