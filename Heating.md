# Building Emissions from Heating

This page describes the analysis of emissions from heating buildings.

## Contents

* [Schema](#schema)

### Schema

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
