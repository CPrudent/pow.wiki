each integration has to memorize all steps of prerequisites (import or integration), notably the last date of running \
it has to be done if one of these prerequisites is more recent and exists difference (between new prerequisite and previous integration) \
raise an error if one is missing

```json
{ "EACH-PREREQUISITE-1" : "ID-1", "EACH-PREREQUISITE-2" : "ID-2", ,"EACH-PREREQUISITE-n" : "ID-n" }
```

***

# FR-ADDRESS-LAPOSTE

* FR-ADDRESS-LAPOSTE-LINK
  * address is composed w/ area, street and optionnaly housenumber and complement.
* FR-ADDRESS-LAPOSTE-AREA
  * area is a combined part of zipcode and municipality (or even old municipality, following events for municipality). A municipality can have more than one zipcode, likewise more than one area.
* FR-ADDRESS-LAPOSTE-STREET
  * street of municipality.
* FR-ADDRESS-LAPOSTE-HOUSENUMBER
  * housenumber of street.
* FR-ADDRESS-LAPOSTE-COMPLEMENT
  * complement can be associate to a street or a housenumber.
* FR-ADDRESS-LAPOSTE-XY
  * localization (XY) of an address (street or housenumber).

***

# FR-ADDRESS

* FR-ADDRESS-LAPOSTE

***

# FR-TERRITORY-LAPOSTE

* FR-TERRITORY-LAPOSTE-AREA
* FR-TERRITORY-LAPOSTE-SUPRA
* FR-TERRITORY-IGN-GEOMETRY
  * change of geometry (municipality) involve need to recalculate geometry of area.

***

# FR-TERRITORY-LAPOSTE-AREA

* FR-TERRITORY-LAPOSTE-AREA-ADD-OR-DEL
  * area changes as creation or deletion
* FR-TERRITORY-LAPOSTE-AREA-UPDATE
  * area changes as modification
* FR-MUNICIPALITY-EVENT-INSEE
  * change events for municipality (supplied by INSEE). These can be merge of many municipalities, unmerge, or simply change of name.

# FR-TERRITORY-LAPOSTE-SUPRA

* FR-TERRITORY-LAPOSTE-AREA
  * area addresses (to determine best organization, w/ bigger number grouped by zipcode)
* FR-ADDRESS-LAPOSTE-DELIVERY-ORGANIZATION
  * delivery organization (relation of address w/ organization, namely which PDC (or PPDC) serve it)
* FR-TERRITORY-LAPOSTE-ORGANIZATION
  * organization (hierarchy of postal sites, as BP, PDC, PPDC, REX)

***

# FR-TERRITORY

* FR-TERRITORY-LAPOSTE
* FR-TERRITORY-INSEE
* FR-TERRITORY-IGN
* FR-TERRITORY-BANATIC
* FR-MUNICIPALITY-EVENT-INSEE
* FR-ADDRESS-LAPOSTE-DELIVERY-POINT

NOTE:
all these data have to be updated, according to more recent municipality events (annual data from INSEE)
specially if data are not periodically refreshed, which is the case of LAPOSTE addresses : each beginning of year, we have to apply new municipality events
