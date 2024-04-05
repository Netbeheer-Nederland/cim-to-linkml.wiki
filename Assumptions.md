# Assumptions

* Inside a package, class names are unique, i.e. a name identifies a class
  * There are very few exceptions, for which the occurrence with the lowest object ID in the database is selected. The others are skipped. Whenever this happens it is logged.