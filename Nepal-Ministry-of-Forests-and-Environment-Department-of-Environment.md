## Overview

The Nepal Ministry of Forests and Environment Department of Environment provides air quality monitoring through its site at https://pollution.gov.np/. The portal has a country-wide dashboard and location specific dashboards.

### Country dashboard

<img width="600" alt="Screenshot 2023-08-09 at 9 06 19 AM" src="https://github.com/openaq/openaq-fetch/assets/8487728/dd8c25f5-95a4-4122-9c97-89c275e26120">

### Location dashboard

<img width="600" alt="Screenshot 2023-08-09 at 9 06 42 AM" src="https://github.com/openaq/openaq-fetch/assets/8487728/bbc1afc9-a640-4e0a-83cc-3d7a4e3c880d">

## API

The website dashboards are powered by an API: https://pollution.gov.np/gss/api/ but there does not seem to be any technical documentation to support the API. 


### Endpoints


#### https://pollution.gov.np/gss/api/station/{station_id}/data-series

Providers information on the parameters measured by station


##### path params

* station_id - the unique station ID 

##### Results

```json
[
    {
        "qc_rules": null,
        "parameter_unit": {
            "symbol": "°C",
            "name": "Degree Centigrade",
            "id": 1
        },
        "property": "Continuous",
        "table": null,
        "tolerance": 0,
        "start_time": "00:00",
        "interval": null,
        "parameter_unit_id": 1,
        "parameter_id": 3,
        "name": "Air Temperature Inst",
        "id": 1711
     },...
]

```




#### https://pollution.gov.np/gss/api/observation?

Provides pollutant values for a given series_id and time period.

##### Query params


* series_id (required) - this appears to be an identifier for both station and pollutant. e.g. 1676 provides the PM2.5 values for station #69 Hetauda

* date_from (required) - a datetime (YYY-mm-ddTHH:MM:SS without timezone) 

* date_to (required) - a datetime (YYY-mm-ddTHH:MM:SS without timezone) 


##### Results

Returns a `data` array with objects containing a `datetime` and `value`. `datetime` is the minutely period (time-ending vs time-beginning is unclear) and is shown in UTC. 

```json
{
    "parameter_name": "PM2.5 Inst",
    "parameter_code": "PM2.5_I",
    "series_name": "PM2.5 Inst",
    "data": [
        {
            "datetime": "2023-08-04T00:00:00+00:00",
            "value": 9.69999980927
        },
        {
            "datetime": "2023-08-04T00:01:00+00:00",
            "value": 11.1999998093
        }...
     ]
}
```

e.g. https://pollution.gov.np/gss/api/observation?series_id=2482&date_from=2023-08-04T00:00:00&date_to=2023-08-09T09:03:51


### Instruments

There is little to no information on the types of instruments used. More research is needed.



