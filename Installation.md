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
* -- build DB
* $POW_DIR_ROOT/bin/admin/db.objects.d/db.objects.sh
* -- restore LAPOSTE data (if available)
* $POW_DIR_ROOT/bin/admin/fr/restore.sh
