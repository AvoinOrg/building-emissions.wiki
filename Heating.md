# Building Emissions from Heating

This page describes the analysis of emissions from heating buildings.

## Contents

* [Schema](#schema)
* [Datasets](#datasets)
* [Analysis](#analysis)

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
    "heating_demand_factor": "Heating demand factor in GWh per meters squared, annually",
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

| Dataset name | Provider/Link | Usage |
| :--- | :--- | :--- |
| GADM | [GADM](https://gadm.org/download_world.html) | Defines the country boarders |
| Thermal climate zones of the world | [FAO](https://data.apps.fao.org/map/catalog/srv/eng/catalog.search?id=14056&currTab=simple#/metadata/68790fd0-690c-11db-a5a5-000d939bc5d8) | Defines global climate variation |
| Heating Degree Days | [PANGEA](https://doi.pangaea.de/10.1594/PANGAEA.903123?format=html#download) | Alternative to above (requires classification) |
| Gross floor area FIN | [Statisticts Finland](https://pxnet2.stat.fi:443/PXWeb/sq/bbbc87b2-eab7-477e-8ef2-c6f161bb3b65) | Basis for estimating global floor areas (Updated 2020) |
| Gross floor area FIN | [./data/Buildings/FIN\*2019\*.csv](this link needs updating) | As above, 2019 |
| Natural Earth Countries | [Admin 0 - Countries version 4.1.0](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-admin-0-countries/) | Used to map countries to continents

## Analysis

Here the analysis is outlined in order of the steps performed. In general the subsections here mirror the project models used in the analysis.

### Parse

The data come from many sources so the first step is to transform the columns names to make the analysis easier to manage.

**Input datasets:**

In this table, external datasets are named, datasets created as a part of the analysis are marked with a star (\*).

| Dataset name | Name used in the analysis | Geometry | Original attribute names | Attribute names used in the analysis | data types |
| :--- | :--- | :--- | :---| :--- | :---|
| CT\* | `climatetrace_countries` | no geometry | "name", "alpha2", "alpha3" | "country_name", "iso2_code", "iso3_code" | "string", "string", "string" |
| Avoin\* | `countries_data` | no geometry | "Alpha-3 code", "Name", "Population density", "Emission factor tCO2/GWh" | "iso3_code", "country_name", "pop_density", "emission_factor" | "string", "string", "float64", "float64" |
| Avoin\* | `heating_demand_data` | no geometry | "Climate zone", "\[GWh/(m2,a)\]" | "climate_zone", "heating_demand_factor" | "int64", "float64" |
| Avoin\* | `manual_continents_data` | no geometry | "Alpha-3 code", "Name", "Closest continent" | "iso3_code", "country_name", "continent_name" | "string", "string", "string" |
| Natural Earth Countries | `ne_countries_continents` |  no geometry | "CONTINENT", "ADM0_A3" | "continent_name", "iso3_code" | "string", "string" |
| Avoin\* | `on_site_heat_data` | no geometry | "Continent", "On-site heating energy generation factors", " Heated floor area factors", "on-site heated floor area factor" | "continent_name", "oheg_factor", "hfa_factor", "ohfa_factor" | "string", "float64", "float64", "float64" |

\* CT: dataset has been provided by climate trace

\* Avoin: dataset has been created as a part of the analysis