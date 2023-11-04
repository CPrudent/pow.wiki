each integration has to memorize all steps of prerequisites (import or integration), notably the last date of running \
it has to be done if one of these prerequisites is more recent and exists difference (between new prerequisite and previous integration) \
raise an error if one is missing

```json
{ "EACH-PREREQUISITE-1" : "ID-1", "EACH-PREREQUISITE-2" : "ID-2", ,"EACH-PREREQUISITE-n" : "ID-n" }
```

***

# FR-ADDRESS-LAPOSTE

* FR-ADDRESS-LAPOSTE-LINK
* FR-ADDRESS-LAPOSTE-AREA
* FR-ADDRESS-LAPOSTE-STREET
* FR-ADDRESS-LAPOSTE-HOUSENUMBER
* FR-ADDRESS-LAPOSTE-COMPLEMENT
* FR-ADDRESS-LAPOSTE-XY

***

# FR-ADDRESS

* FR-ADDRESS-LAPOSTE

***

# FR-TERRITORY-LAPOSTE

* FR-TERRITORY-LAPOSTE-AREA
* FR-TERRITORY-LAPOSTE-SUPRA

***

# FR-TERRITORY-LAPOSTE-AREA

* FR-TERRITORY-LAPOSTE-AREA-ADD-OR-DEL
* FR-TERRITORY-LAPOSTE-AREA-UPDATE
* FR-MUNICIPALITY-EVENT-INSEE

# FR-TERRITORY-LAPOSTE-SUPRA

* FR-TERRITORY-LAPOSTE-AREA
  * addresses (to determine best organization, w/ bigger number grouped by zipcode)
* FR-ADDRESS-LAPOSTE-DELIVERY-ORGANIZATION
  * delivery organization (connection of address w/ organization, namely which PDC (or PPDC) serve it)
* FR-TERRITORY-LAPOSTE-ORGANIZATION
  * organization (hierarchy of postal sites, as BP, PDC, PPDC, REX) w/ ROC/REGATE ids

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
