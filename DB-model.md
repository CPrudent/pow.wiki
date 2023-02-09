```mermaid
---
title: DB model
---
erDiagram
  ADDRESS ||--o{ TERRITORY : belongsTo
  ADDRESS }|--o{ REFERENCE : match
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
    string level
    string code
    string name
    int population
    float altitude_min
    float altitude_max
    float area
    geometry shape_native
    geometry shape_simplify
    hstore properties "collection of key/value"
    string code_district_parent FK
    string code_district_global_parent FK
    string code_department_parent FK
    string code_epci_parent FK
    string code_region_parent FK
    string code_subcountry_overseas_parent FK
    string code_country_parent FK
    string code_zipcode_parent FK
    string code_ppdc_parent FK
    string code_dex_parent FK
    string[] code_adjoining
  }
  REFERENCE {
    int id PK
    int id_address FK
    string source
    string id_source
  }
```