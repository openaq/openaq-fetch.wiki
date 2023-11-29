>notes:
*important* Aug '23 api changes from " https://data.epa.gov.tw/ " to " https://data.moenv.gov.tw/ *UPDATE*

# Overview
85 Stations

*Data is reported hourly, with the latest measurements coming from 2 urls that aggregate the municipal and non-municipal stations.*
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
- [swagger docs](https://data.epa.gov.tw/swagger/en/) *needs API Key*
- [station coords and IDs](https://data.epa.gov.tw/api/v2/aqx_p_07?${<your-api-key>})
- [hourly data](https://data.epa.gov.tw/api/v2/aqx_p_13?${<your-api-key>})
- [station map](https://airtw.epa.gov.tw/CHT/EnvMonitoring/Central/article_station.aspx)
- [api terms](https://data.epa.gov.tw/api-term) says user with an api key can make 5000 requests a day
- [stations endpoint](https://airtw.moenv.gov.tw/gis_ajax.aspx?Type=GetAQInfo&Layer=EPA&QueryTime=2023/11/28%2009:00:00)

*ALL LATEST DATA*

*municipal*

https://data.epa.gov.tw/api/v2/aqx_p_133?api_key=<api key>

*non-municipal*

https://data.epa.gov.tw/api/v2/aqx_p_134?api_key=<api key>

## LICENSE
[Reference](https://www.moenv.gov.tw/Page/7CED63B63DB9E5DF)
CC license terms 4.0 (CC BY 4.0)


## Issue reference
#763
