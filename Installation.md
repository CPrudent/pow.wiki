to install the application,
first declare 3 variables, as :
```
POW_DIR_ROOT which is the root of the cloned code, from https://github.com/christopheprudent/pow.git
POW_DIR_DATA to implements trees for data
POW_USER to declare which user will be used to execute POW (adding code into its .bashrc)
```

after that, it's time to install packages, build the database, ...\
log in with $POW_USER, and run:
* -- packages
* $POW_DIR_ROOT/bin/admin/install.sh
* -- restore COUNTRY data (if available), here FR-postal data
* $POW_DIR_ROOT/bin/admin/fr/restore.sh
* -- build DB
* $POW_DIR_ROOT/bin/admin/db.objects.d/db.objects.sh --relocate yes  --constant yes --correction yes

the option _relocate_ allows to put restored data into POW's country schema (by example, fr for France)\
the option _constant_ initiates some data (once) from restored data (lists of)\
the option _correction_ applies some corrections on restored data