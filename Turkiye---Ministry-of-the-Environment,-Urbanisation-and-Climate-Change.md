
## Overview

The Türkiye Cumhuriyeti Çevre, Şehircilik ve İklim Değişikliği Bakanlığı (Ministry of Environment, Urbanisation and Climate Change) site provides a map with AQ values fed by an API. 

- Frequency: once an hour, on the hour


## Checklist 

- [x] Provides raw values
- [x] Provide lat,lng values for locations
- [x] provides locations list 


## Pollutants 
mostly µg/m3 from what Ive seen
* SO2- 
* NO2 - 
* CO - 
* O3 - 
* PM10 - 
* PM25 - 
* SO2_N - 
* NO2_N - 
* CO_N - 
* O3_N - 
* PM10_N - 
* PM25_N - 
* CO_1 -
* O3_1 - 
* PM10_1 - 


## URL

THe map seems to be fed by a this endpoint via an HTTP POST request.

https://sim.csb.gov.tr/SERVICES/airquality

<img width="1552" alt="sim_site_screenshot" src="https://user-images.githubusercontent.com/67290377/200675176-2581cef8-8dc4-4dea-80dd-195bfd3a2e79.png">


## Locations list

https://sim.csb.gov.tr/Services/GetAirQualityStations?type=0


Notes:
* returns lat,lng as WKT




## Locations endpoints

