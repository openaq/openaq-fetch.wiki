## Overview

The Taiwan Environmental Protection Administration (EPA) maintains a site showing real time ambient air monitoring data from municipal and non-municipal monitoring sites in Taiwan. While the site maintains an API ([swagger docs](https://data.moenv.gov.tw/swagger/en/)), signing up for an API key may require a Taiwan national ID number, and requesting the API key has not been successful.

https://airtw.moenv.gov.tw/
[](https://airtw.epa.gov.tw/ENG/default.aspx)
<img width="1528" alt="Screenshot 2022-12-14 at 5 17 05 PM" src="https://user-images.githubusercontent.com/67290377/207736058-2df369e2-7635-4367-ab32-a4c90bdaaf8d.png">

## Accessing data

As of November 2023, there are 85 active stations reporting air quality and other meteorological data ([station map](https://airtw.moenv.gov.tw/CHT/EnvMonitoring/Central/article_station.aspx)). 

Currently, data can be obtained are by requesting the measurements for each station using the station ID:  
https://airtw.moenv.gov.tw/json/airlist/airlist_{station_id}_{yyyyMMddHH}.json  

We can then join that measurement object to the appropriate station object from the stations endpoint to get the station name and location information:  
https://airtw.moenv.gov.tw/gis_ajax.aspx?Type=GetAQInfo&Layer=EPA&QueryTime=yyyy/MM/DD%20hh:mm:ss  


## Resolution
- Data frequency: hourly / daily
- Historical data access: 1 year


## Pollutants and Meteorological Parameters 

### Pollutants

| Description                 | Key          | Unit   |
|-----------------------------|--------------|--------|
| Nitrous Oxides              | NOx          | ppb    |
| Particulate Matter ≤ 10 μm  | PM10         | μg/m³  |
| Total Hydrocarbons          | THC          | ppm    |
| Carbon Monoxide             | CO           | ppm    |
| Methane                     | CH4          | ppm    |
| Sulfur Dioxide              | SO2          | ppb    |
| Particulate Matter ≤ 2.5 μm | PM2.5        | μg/m³  |
| Nitrogen Dioxide            | NO2          | ppb    |
| Non-Methane Hydrocarbons    | NMHC         | ppm    |
| Nitric Oxide                | NO           | ppb    |
| Ozone                       | O3           | ppb    |

### Meteorological Parameters

| Description            | Key          | Unit    |
|------------------------|--------------|---------|
| Rainfall               | RAINFALL     | mm      |
| Relative Humidity      | RH           | %       |
| Ambient Temperature    | AMB_TEMP     | ℃       |
| Wind Speed             | WIND_SPEED   | m/sec   |
| Wind Direction         | WIND_DIREC   | degrees |
| Wind Direction (Hourly)| WD_HR        | degrees |
| Atmospheric Pressure   | PRESSURE     | hPa     |
| Wind Speed (Hourly)    | WS_HR        | m/sec   |
| Rain Intensity         | RAIN_INT     | mm      |

## URL Reference
>The API is not being utilized currently as we were unable to obtain an API key
- swagger docs -> *needs API Key*  
https://data.moenv.gov.tw/swagger/en/
- station coordinates and IDs  
https://data.moenv.gov.tw/api/v2/aqx_p_07?${api-key}
- hourly data  
https://data.moenv.gov.tw/api/v2/aqx_p_13?${api-key}
- station map  
https://airtw.moenv.gov.tw/CHT/EnvMonitoring/Central/article_station.aspx
- api terms says user with an api key can make 5000 requests a day  
https://airtw.moenv.gov.tw/api-term

*API DATA*
- *municipal:*  
https://data.epa.gov.tw/api/v2/aqx_p_133?api_key=<api key>  

- *non-municipal:*  
https://data.epa.gov.tw/api/v2/aqx_p_134?api_key=<api key>  


## Terms of Use
CC license terms 4.0 (CC BY 4.0)  
https://www.moenv.gov.tw/Page/7CED63B63DB9E5DF

## Other considerations
We should continue to reach out in hopes of obtaining an API key from the Taiwan Environmental Protection Administration