# Building Emissions from Heating

This page describes the analysis of emissions from heating buildings.

## Contents

* [Attributes](#attributes)
* [Raw Datasets](#raw-datasets)
* [Analysis](#analysis)
    - [Ingest](#ingest)
    - [Aggregate](#aggregate)
    - [Calculate](#calculate)
        + [Floor Area Estimates](#floor-area-estimates)
        + [Emission Estimates](#emission-estimates)
    -  [Assemble](assemble)

## Attributes

Since there are many datasets involved in this analysis from different sources, attribute names are standardised as follows.

Before working with raw data, make sure to parse column names first to make querying data structures smooth. Add new attributes to this list for easy reference.

```json
{
    "climate_zone": "The climate zone of the feature",
    "continent_name": "The common name of the continent in English",
    "country_area": "The area of the country in meters squared",
    "country_name": "The common name of the country in English",
    "emission_factor": "Emission factor in tonnes CO2 per GWh",
    "estimated_emissions": "Emission estimation in tonnes CO2",
    "estimated_floor_area": "The estimated (building) floor area in meters squared",
    "estimated_heat_demand": "The estimated heating demand for a given area, product of estimated_floor_area and heating_demand_factor",
    "gross_floor_area": "Gross floor area measured in m2",
    "heating_demand_factor": "Heating demand factor in GWh per meters squared, annually",
    "hfa_factor": "Heated floor area factor, the percentage of floor area that is heated",
    "iso3_code": "The ISO alpha-3 code for the country",
    "m2_area": "The area of the feature in meters squared",
    "observation_year": "Year of observation of statistics",
    "oheg_factor": "On-site heating energy generation factor, the percentage of of non-district heating",
    "ohfa_factor": "On-site heated floor area factor, the percentage of non-district heated floor area, product of oheg and hfa",
    "pop_density": "Population density",
    "total_estimated_floor_area": "Aggregated estimated floor area estimates by country",
    "total_estimated_heat_demand": "Aggregated estimated heat demand estimates by country",
    "total_estimated_emissions": "Aggregated estimated emission estimates by country"
}
```

> **Tips**
> * Check out the [Attribute naming conventions](home#attribute-naming-conventions) in the main page before choosing a name for a new feature column.
> * Append new attribute names and description to this list in alphabetical order (add units in the description!).

## Raw Datasets

| Dataset name | Provider/Link | Usage |
| :--- | :--- | :--- |
| GADM | [GADM](https://gadm.org/download_world.html) | Defines the country boarders |
| Thermal climate zones of the world | [FAO](https://data.apps.fao.org/map/catalog/srv/eng/catalog.search?id=14056&currTab=simple#/metadata/68790fd0-690c-11db-a5a5-000d939bc5d8) | Defines global climate variation |
| Heating Degree Days | [PANGEA](https://doi.pangaea.de/10.1594/PANGAEA.903123?format=html#download) | Alternative to above (requires classification) |
| Gross floor area by year | [Statisticts Finland](https://pxnet2.stat.fi:443/PXWeb/sq/923f0085-6e19-42c3-a9ae-b0670416a103), [csv](https://pxnet2.stat.fi:443/PXWeb/sq/069d8d76-71a1-45d8-9cc8-4af6d380e855) | Basis for estimating global floor areas (Updated 2020) |
| Natural Earth Countries | [Admin 0 - Countries version 4.1.0](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-admin-0-countries/) | Used to map countries to continents

## Analysis

Here the analysis is outlined in order of the steps performed. In general the subsections here mirror the project models used in the analysis.

### Ingest

The data come from many sources so the first step is to transform the columns names to make the analysis easier to manage. The following table summarises the datasets and how they are parsed. This is handled by the code in the ingest folder.

**Input datasets:**

In this table, external datasets are named and **bolded**, datasets created as a part of the analysis are marked with a star (\*).

The datasets containing area have been pre-computed with GIS software. Porting those calculations into this repository could be done in the future. See table in previous section for all **raw datasets**.

| Count| Dataset origin | Name used in the analysis | Geometry | Original attribute names | Attribute names used in the analysis | data types |
| :--- | :--- | :--- | :--- | :---| :--- | :---|
| 1 | Avoin\* | `areas_countries_data` | geometry calculated from **GADM** | "iso3_code", "m2_area" | "iso3_code", "m2_area" | "string", "float64" |
| 2 | Avoin\* | `areas_zones_data` | geometry calculated from **GADM** + **Thermal climate zones of the world** | "iso3_code", "climate_zone", "m2_area" | "iso3_code", "climate_zone", "m2_area" | "string", "int64", "float64" |
| 3 | **Gross floor area by year** | `building_statistics_fin` | no geometry | "Year", "Total Gross floor area (m2)" | "observation_year", "gross_floor_area" | "int64", "float64" |
| 4 | CT\* | `climatetrace_countries` | no geometry | "name", "alpha2", "alpha3" | "country_name", "iso2_code", "iso3_code" | "string", "string", "string" |
| 5 | Avoin\* | `countries_data` | no geometry | "Alpha-3 code", "Name", "Population density", "Emission factor tCO2/GWh" | "iso3_code", "country_name", "pop_density", "emission_factor" | "string", "string", "float64", "float64" |
| 6 | Avoin\* | `heating_demand_data` | no geometry | "Climate zone", "\[GWh/(m2,a)\]" | "climate_zone", "heating_demand_factor" | "int64", "float64" |
| 7 | Avoin\* | `manual_continents_data` | no geometry | "Alpha-3 code", "Name", "Closest continent" | "iso3_code", "country_name", "continent_name" | "string", "string", "string" |
| 8 | **Natural Earth Countries** | `ne_countries_continents` |  no geometry | "CONTINENT", "ADM0_A3" | "continent_name", "iso3_code" | "string", "string" |
| 9 | Avoin\* | `on_site_heat_data` | no geometry | "Continent", "On-site heating energy generation factors", " Heated floor area factors", "on-site heated floor area factor" | "continent_name", "oheg_factor", "hfa_factor", "ohfa_factor" | "string", "float64", "float64", "float64" |

\* CT: dataset has been provided by climate trace

\* Avoin: dataset has been created as a part of the analysis

## Aggregate

The aggregation steps are catalogued in the main Jupyter Notebook of the project. The aggregated dataset separates countries into climate zones so there are multiple rows for each country after this step. Each row from this dataset is referred to as a "country-climate-zone" in this documentation.

## Calculate

There are two things to calculate: floor area estimates for the country-climate-zone and the emissions estimates for the country-climate-zone.

### Floor Area Estimates

Estimates is based on the predictors:

&nbsp; &nbsp; ***area_ratio*** = ***f&alpha;<sub>r</sub>*** / ***c&alpha;<sub>r</sub>***

&nbsp; &nbsp; ***population_ratio<sub>i</sub>*** = ***&rho;<sub>i</sub>*** / ***&rho;<sub>r</sub>***

where,

&nbsp; &nbsp; ***f&alpha;<sub>r</sub>*** is the floor area from the reference country

&nbsp; &nbsp; ***c&alpha;<sub>r</sub>*** is the country area from the reference country

&nbsp; &nbsp; ***&rho;<sub>r</sub>*** is the population density from the reference country

&nbsp; &nbsp; ***&rho;<sub>i</sub>*** is the population density from country ***i*** .


The estimated floor area is then:

&nbsp; &nbsp; ***estimated_floor_area<sub>i</sub>*** = ***area_ratio*** &nbsp;x&nbsp; ***population_ratio*** &nbsp;x&nbsp; ***c&alpha;<sub>i</sub>***

where,

&nbsp; &nbsp; ***c&alpha;<sub>i</sub>*** is the country area from the country ***i*** .

This formula can also be thought of in terms of a 'baseline ratio':

&nbsp; &nbsp; ***baseline_ratio*** = ***area_ratio*** &nbsp;x&nbsp; (***population_ratio*** / ***&rho;<sub>i</sub>***)

then,

&nbsp; &nbsp; ***estimated_floor_area<sub>i</sub>*** = ***baseline_ratio*** &nbsp;x&nbsp; ***&rho;<sub>i</sub>*** &nbsp;x&nbsp; ***c&alpha;<sub>i</sub>*** .

> Note: this is designed with a single reference country in mind.
> 
> Attention! Make sure the inputs to the ratios all have the same units!

### Emission Estimates

Emissions are estimated based on the following linear formula:

&nbsp; &nbsp; ***estimated_emissions<sub>i</sub>*** = ***&alpha;<sub>i</sub>*** &nbsp;x&nbsp; ***&sigma;<sub>i</sub>*** &nbsp;x&nbsp; ***&tau;<sub>i</sub>*** &nbsp;x&nbsp; ***&omega;<sub>i</sub>***

where,

&nbsp; &nbsp; ***&alpha;<sub>i</sub>***  is the estimated floor area of area ***i***

&nbsp; &nbsp; ***&sigma;<sub>i</sub>*** is the on-site heated floor area factor of country ***i***

&nbsp; &nbsp; ***&tau;<sub>i</sub>***  is the heating demand factor in GWh per meters squared for country ***i***

&nbsp; &nbsp; ***&omega;<sub>i</sub>***  is the emission factor in tonnes CO2 per GWh for country ***i*** .


## Assemble

In this step, the emissions for each country are summed and the data is cleaned up ready for production.