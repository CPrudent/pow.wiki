each integration has to memorize all steps of prerequisites (import or integration), notably the last date of running \
it has to be done if one of these prerequisites is more recent and exists difference (between new prerequisite and previous integration) \
raise an error if one is missing

***

# FR-TERRITORY-LAPOSTE

* LAPOSTE
  * addresses (to determine best organization, w/ bigger number of linked addresses)
  * delivery organization (connection of address w/ organization)
  * organization (hierarchy of postal sites)

IO history
```json
{
  "laposte" : {
    "address" : "io_ID"
    , "delivery_organization" : "io_ID"
    , "organization" : "io_ID"
  }
}
```

***

# FR-TERRITORY

prerequisites:
* INSEE
  * territories (municipality, department, region, ...)
  * municipality events
* IGN
  * territories (municipality, department, region, ...)
* BANATIC territories (EPCI)
  * territories (setof municipalities)
* LAPOSTE
  * territories ([FR-TERRITORY-LAPOSTE](#FR-TERRITORY-LAPOSTE))
  * addresses, notably areas (w/ sets of relation between INSEE municipality, postal zipcode and possible old INSEE municipality)
  * delivery points (used to build geometry of address area & zipcode)

NOTE:
all these data have to be updated, according to more recent municipality events (annual data from INSEE)
specially if data are not periodically refreshed, which is the case of LAPOSTE addresses : each beginning of year, we have to apply new municipality events

IO history
```json
{
  "insee" : {
    "territory" : "io_ID"
    , "municipality_event" : "io_ID"
  }
  , "ign" : {
    "territory" : "io_ID"
  }
  , "banatic" : {
    "territory" : "io_ID"
  }
  , "laposte" : {
    "territory" : "io_ID"
    , "delivery_point" : "io_ID"
  }
}
```

integration has to be done if
* more recent INSEE territories and exists difference w/ actual public territory 
* more recent IGN territories and exists difference w/ actual public territory
* more recent BANATIC territories and exists difference w/ actual public territory
* more recent LAPOSTE territories and exists difference w/ actual public territory
* more recent INSEE municipality events
  * LAPOSTE : apply changes to address areas
  * else raise a warning to prevent
