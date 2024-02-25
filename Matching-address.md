# what's matching an address ? given an input address, search for this in referential that matches the best !

moreover, we can identify two main methods to do that, as:
* **textual matching** (with literal items)
* **positional matching** (with XY coordinates)

## textual matching
this matching process is strongly attached to the country of the address, due to postal organization and composed elements with theirs reserved parts
following describe french (FR) usecase

an french address can be composed by six rows, as:
1. people (gender, firstname, lastname) or company
2. building complement as (stairs, apartment, ...)
3. address complement as (residence, house subdivision, building, ...)
4. name of street, with optional housenumber
5. area precision (neighborhood, locality, old municipality)
6. postcode and municipality

referential address is available for the four last rows (from row 3 to row 6), from more precise to more general

the matching process would respect a top-down method, filtering successive (sub)element with previous result, but with possible backwards (due to errors, similar names, ...)
correct match indeed can be confirmed by a more precise element, which depends of another more general than the one up now retained!

many particular cases exist, which can disturb linear top-down method!
for example, street with namesakes, but different postcode : the valid matched address can be detected tardily, only with a housenumber (which exist on a street, but not on another one)

:+1: so, matching process has to be fexible enough to be able to redefine an element, forwarding sub-elements
