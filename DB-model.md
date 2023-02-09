```mermaid
---
title: DB model
---
erDiagram
  ADDRESS ||--o{ TERRITORY : belongsTo
  ADDRESS ||--o{ STREET : contains
  ADDRESS ||--o{ HOUSENUMBER : contains
  ADDRESS ||--o{ COMPLEMENT : contains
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
    int population
    float altitude_min
    float altitude_max
  }
```