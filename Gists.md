### Filter non-normative package
Elegant way to filter non-normative packages:

```python
def is_normative_package(qname: str):
    non_normative_qnames = [
        "TC57CIM.IEC61968.DocIEC61968",
        "TC57CIM.IEC61968.InfIEC61968",
        "TC57CIM.IEC61970.Dynamics.StandardModels.InfHVDCDynamics",
        "TC57CIM.IEC61970.InfIEC61970",
        "TC57CIM.IEC62325.DocIEC62325",
        "TC57CIM.IEC62325.InfIEC62325",
    ]
    return not any(map(qname.startswith, non_normative_qnames))
```

### Immutable way of updating gathered dependent classes/enums

```python
merge_dict = partial(reduce, or_)

gen_class_with_deps = partial(_gen_class_with_deps, uml_project=uml_project)
results = zip(*map(gen_class_with_deps, uml_classes))
try:
    classes, enums = map(merge_dict, results)
except ValueError:
    classes, enums = {}, {}

```
