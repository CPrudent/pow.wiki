```mermaid
---
title: DB model
---
erDiagram
  ADDRESS ||--o{ TERRITORY : belongs_to
  TERRITORY }o--|{ TERRITORY_PARENT : linked_to
  ADDRESS }|--|| REFERENCE : matches
  ADDRESS }o--o{ XY : owns
  ADDRESS |o--|{ STREET : contains
  ADDRESS |o--|{ HOUSENUMBER : contains
  ADDRESS |o--|{ COMPLEMENT : contains
  ADDRESS {
    int id PK
    int id_parent FK "internal reference to link with parent"
    int id_territory FK
    int id_street FK
    int id_housenumber FK
    int id_complement FK
  }
  XY {
    int id PK
    int id_address FK
    string kind "kind of, as INSPIRE"
    string source
    geometry geom
  }
  STREET {
    int id PK
    string name
    string descriptors "category for each item, as : typeof street, title, article, firstname, name, ..."
    int[] as_words "array of numbers of word(s) of each item"
    string name_normalized "normalized name if greater than 32 characters (NN-38)"
    string descriptors_normalized
    int[] as_words_normalized
  }
  HOUSENUMBER {
    int id PK
    int number
    string extension
  }
  COMPLEMENT {
    int id PK
    string name
    string name_normalized
  }
  TERRITORY {
    int id PK
    string country "code ISO-3166, like FR for France"
    string level
    string code
    string name
    int population
    float altitude_min
    float altitude_max
    float area
    hstore attributs "collection of key/value"
    string[] codes_adjoining "list of adjoining territories"
    geometry geom_native
    geometry geom_world "simplified and transformed as WGS84 (SRID-4326)"
  }
  TERRITORY_PARENT {
    int id_address PK
    int id_parent PK
  }
  REFERENCE {
    int id PK
    int id_address FK
    string source
    string id_source "to store ID of the source, CEA for RAN"
  }
```
**address** and **territory** are the main tables
* the first one aims to be the reference of all addresses of the country, with composed elements as street, housenumber, ... and geolocalization (XY)
* the last one inventories all the cuttings (administrative, postal) of the country, like district, department, zipcode, ...

definition of _address_ \
\
idea is to build data dictionary for each element (street, housenumber, ...), and then link an address to its composed items \
a question remains about extension of housenumber : similarly specific dictionary or extension is part of the housenumber ? a first implementation is based on second choice \
an address can have many XY (so association) as INSPIRE style: POSTAL, ENTRANCE, BUILDING, STAIRCASE, UNIT, PARCEL, AREA, ... and others issued from LAPOSTE/IGN a priori not referenced, like MUNICIPALITY_CENTER, TOWN_HALL, STREET_CENTER ... \
an address can be associated to others references (with REFERENCE association) : postal data (RAN) with CEA ids, BAL data, and others like IRIS, parcels, ...

definition of _territory_ \
\
some remarks:
* not available still for altitude (no referential data found)
* native geometries only for 'municipality subsection' level, world geometries are then initialized (from native geometry) to others levels
