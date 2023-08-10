>notes:
*important* Aug '23 api changes from " https://data.epa.gov.tw/ " to " https://data.moenv.gov.tw/ *UPDATE*

# Overview
[map](https://airtw.epa.gov.tw/ENG/default.aspx)
<img width="1528" alt="Screenshot 2022-12-14 at 5 17 05 PM" src="https://user-images.githubusercontent.com/67290377/207736058-2df369e2-7635-4367-ab32-a4c90bdaaf8d.png">
[site](https://data.epa.gov.tw/en)
<img width="1764" alt="Screenshot 2022-12-14 at 6 22 08 PM" src="https://user-images.githubusercontent.com/67290377/207743670-2d045ce6-f87e-4964-8917-27789207e300.png">

## Resolution
- Data frequency: hourly *Updates daily*
- Historical data access: 1 year

## Pollutants and units
- pm25 ug/m3
[/aqx_p_02](https://data.epa.gov.tw/swagger/en/#/air/get_aqx_p_02)
- pm10 ug/m3
- o3 ppb
- so2 ppb
- no2 ppb
- co ppm

## Data urls
- [swagger docs](https://data.epa.gov.tw/swagger/en/) *needs API Key*
- [station coords and IDs](https://data.epa.gov.tw/api/v2/aqx_p_07?${<your-api-key>})
- [hourly data](https://data.epa.gov.tw/api/v2/aqx_p_13?${<your-api-key>})
- [station map](https://airtw.epa.gov.tw/CHT/EnvMonitoring/Central/article_station.aspx)
- [api terms](https://data.epa.gov.tw/api-term) says user with an api key can make 5000 requests a day

*ALL LATEST DATA*

*municiple*

https://data.epa.gov.tw/api/v2/aqx_p_133?api_key=150e79ff-9a6d-4a56-b3bd-0995b39b304a 

*non municiple*

https://data.epa.gov.tw/api/v2/aqx_p_134?api_key=150e79ff-9a6d-4a56-b3bd-0995b39b304a 

## Issue reference
#763
