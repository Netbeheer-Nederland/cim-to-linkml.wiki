# Assumptions

* Every row in `t_package` is considered a package, even if the object type in the `t_object` table is `Class`.
  * `StandardModels` (ID 61) is an example of a package that has `Object_Type = Class`, which seems odd.