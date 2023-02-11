```mermaid
---
title: DB model
---
erDiagram
  ADDRESS ||--o{ TERRITORY : belongsTo
  ADDRESS }|--o{ REFERENCE : match
  ADDRESS }o--o{ XY : owns
  ADDRESS |o--o{ STREET : contains
  ADDRESS |o--o{ HOUSENUMBER : contains
  ADDRESS |o--o{ COMPLEMENT : contains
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
    geometry shape_native
    geometry shape_world "transformed as WGS84 (SRID-4326)"
  }
  STREET {
    int id PK
    string name
    string name_normalized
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
    geometry shape_native
    geometry shape_world "simplified and transformed as WGS84 (SRID-4326)"
    hstore properties "collection of key/value"
    string code_district_parent FK
    string code_district_global_parent FK
    string code_department_parent FK
    string code_epci_parent FK "set of districts, knew as EPCI"
    string code_region_parent FK
    string code_subcountry_overseas_parent FK "metropolitan & oversea zones"
    string code_country_parent FK
    string code_zipcode_parent FK "postal code"
    string code_ppdc_parent FK "delivery utility, knew as PPDC/PDC"
    string code_dex_parent FK "postal region"
    string[] code_adjoining "list of adjoining territories"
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

definition of _address_

definition of _territory_

