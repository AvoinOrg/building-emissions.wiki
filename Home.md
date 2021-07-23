# Building Emissions

This project analyses various datasets to produce estimates of the carbon emissions from the buildings sector. You may be interested to update some of the datasets or methods, or maybe just want to compare results. Results are conveniently published on Climate Trace's platform, if you only want to do the latter. 

The repositiry and this wiki are organised based on the activity that causes emissions, for example heating.

Geography considerations, such as the country boundaries and continent classification, are noted in their own section, as these considerations apply to all sectors.

## Contents

[Geography](geography)
[Heating](heating)
[Contributing](contributing)

## Data

### Geographic data

## Design

### Architecture patterns

### Schema

Since there are many datasets involved in this analysis from different sources, attribute names are standardised as follows.

```json
{
    "continent_name": "The common name of the continent in English",
    "country_name": "The common name of the country in English",
    "emission_factor": "Emission factor in tonnes CO2 per GWh",
    "iso3_code": "The ISO alpha-3 code for the country",
    "hfa_factor": "Heated floor area factor, the percentage of floor area that is heated",
    "oheg_factor": "On-site heating energy generation factor, the percentage of of non-district heating",
    "ohfa_factor": "On-site heated floor area factor, the percentage of non-district heated floor area, product of oheg and hfa",
    "pop_density": "Population density"
}
```

In any processing step, names are parsed at the highest level of a module, so that all sub-modules can use the same attribute names, in hopes to avoid errors in scripts/queries, etc.

### Attribute naming conventions

To keep things clean, attribute names use two parts: `<adjective>_<noun>`.
    
* `adjective` describes the item like an adjective. 
* `noun` tells what kind thing it is like a noun.
* `adjective` and `noun` are separated by an underscore `_`

> **Tips**
> Use the `<adjective>_<noun>` convention when adding new attributes to this project.
> Try to keep attribute names under 20 characters (see examples for how to maintain descriptivity with this constraint)
> Append new attribute names and description to this list in alphabetical order (add units in the description!).

#### Examples

* `iso3_code` is a _code_ (noun) that is of type _iso3_ (adjective).
* `country_name` is a _name_ (noun) that is of type _country_ (adjective)
* `pop_density` is a _density_ (noun) that is of type _population_ shortened to _pop_ (adjective)
* `ohfa_factor` is a _factor_ (aka coefficient) that is of type _ohfa_ (which is an acronym for 'on-site heated floor area')