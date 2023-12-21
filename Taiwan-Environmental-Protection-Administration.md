
# Overview
85 Stations

Currently, our measurement objects are created by requesting the values for each station:   (https://airtw.moenv.gov.tw/json/airlist/airlist_{station_number}_{yyyyMMddHH}.json). 
and joining the measurements to the station objects from the stations endpoint:     
(https://airtw.moenv.gov.tw/gis_ajax.aspx?Type=GetAQInfo&Layer=EPA&QueryTime=2023/11/28%2009:00:00). 
we then join the measurements and stations on key `sitename`, and break out new objects for each parameter from the combined objects.

[](https://airtw.epa.gov.tw/ENG/default.aspx)
<img width="1528" alt="Screenshot 2022-12-14 at 5 17 05 PM" src="https://user-images.githubusercontent.com/67290377/207736058-2df369e2-7635-4367-ab32-a4c90bdaaf8d.png">
[site](https://data.epa.gov.tw/en)
<img width="1764" alt="Screenshot 2022-12-14 at 6 22 08 PM" src="https://user-images.githubusercontent.com/67290377/207743670-2d045ce6-f87e-4964-8917-27789207e300.png">

## Resolution
- Data frequency: hourly / daily
- Historical data access: 1 year

## Pollutants and units 

- 'NOx', 'ppb', 
- 'RAINFALL', 'mm', 
- 'RH', '%', 
- 'PM10', 'μg/m3', 
- 'AMB_TEMP', '℃', 
- 'THC', 'ppm', 
- 'CO', 'ppm', 
- 'CH4', 'ppm', 
- 'WIND_SPEED', 'm/sec', 
- 'WIND_DIREC', 'degrees', 
- 'SO2', 'ppb', 
- 'PM2.5', 'μg/m3', 
- 'NO2', 'ppb', 
- 'WD_HR', 'degrees', 
- 'NMHC', 'ppm', 
- 'NO', 'ppb', 
- 'O3', 'ppb', 
- 'PRESSURE', 'hPa', 
- 'WS_HR', 'm/sec', 
- 'RAIN_INT', '㎜'

## Data urls
>These links have been recorded for posterity. The API is not being utilized currently as we were unable to obtain an API key
- [swagger docs](https://data.moenv.gov.tw/swagger/en/) *needs API Key*
- [station coords and IDs](https://data.moenv.gov.tw/api/v2/aqx_p_07?${<your-api-key>})
- [hourly data](https://data.moenv.gov.tw/api/v2/aqx_p_13?${<your-api-key>})
- [station map](https://airtw.moenv.gov.tw/CHT/EnvMonitoring/Central/article_station.aspx)
- [api terms](https://airtw.moenv.gov.tw/api-term) says user with an api key can make 5000 requests a day

*API DATA*
>Not currently utilized
- *municipal:*

https://data.epa.gov.tw/api/v2/aqx_p_133?api_key=<api key>

- *non-municipal:*

https://data.epa.gov.tw/api/v2/aqx_p_134?api_key=<api key>

### Currently utilized urls:
- measurements https://airtw.moenv.gov.tw/json/airlist/airlist_{station_number}_{yyyyMMddHH}.json
- stations https://airtw.moenv.gov.tw/gis_ajax.aspx?Type=GetAQInfo&Layer=EPA&QueryTime=2023/11/28%2009:00:00

## LICENSE
[Reference](https://www.moenv.gov.tw/Page/7CED63B63DB9E5DF)
CC license terms 4.0 (CC BY 4.0)


## Issue reference
#763
