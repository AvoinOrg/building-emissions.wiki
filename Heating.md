# Building Emissions from Heating

This page describes the analysis of emissions from heating buildings.

## Contents

* [Schema](#schema)
* [Datasets](#datasets)

## Schema

Since there are many datasets involved in this analysis from different sources, attribute names are standardised as follows.

Before working with raw data, make sure to parse column names first to make querying data structures smooth.

```json
{
    "climate_zone": "The climate zone of the feature",
    "continent_name": "The common name of the continent in English",
    "country_area": "The area of the country in meters squared",
    "country_name": "The common name of the country in English",
    "emission_factor": "Emission factor in tonnes CO2 per GWh",
    "hfa_factor": "Heated floor area factor, the percentage of floor area that is heated",
    "iso3_code": "The ISO alpha-3 code for the country",
    "m2_area": "The area of the feature in meters squared",
    "oheg_factor": "On-site heating energy generation factor, the percentage of of non-district heating",
    "ohfa_factor": "On-site heated floor area factor, the percentage of non-district heated floor area, product of oheg and hfa",
    "pop_density": "Population density"
}
```

> **Tips**
> * Check out the [Attribute naming conventions](home#attribute-naming-conventions) in the main page before making a new feature column.
> * Append new attribute names and description to this list in alphabetical order (add units in the description!).

## Datasets

|Dataset | Provider/Link | Usage |
| :--- | :--- | :--- |
| GADM | [GADM](https://gadm.org/download_world.html) | Defines the country boarders |
| Thermal climate zones of the world | [FAO](https://data.apps.fao.org/map/catalog/srv/eng/catalog.search?id=14056&currTab=simple#/metadata/68790fd0-690c-11db-a5a5-000d939bc5d8) | Defines global climate variation |
| Heating Degree Days | [PANGEA](https://doi.pangaea.de/10.1594/PANGAEA.903123?format=html#download) | Alternative to above (requires classification) |
| Gross floor area FIN | [Statisticts Finland](https://pxnet2.stat.fi:443/PXWeb/sq/bbbc87b2-eab7-477e-8ef2-c6f161bb3b65) | Basis for estimating global floor areas (Updated 2020) |
| Gross floor area FIN | [./data/Buildings/FIN\*2019\*.csv](this link needs updating) | As above, 2019 |
| Natural Earth Countries | [Admin 0 - Countries version 4.1.0](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-admin-0-countries/) | Used to map countries to continents
