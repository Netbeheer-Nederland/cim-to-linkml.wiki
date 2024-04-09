#### Filter non-normative package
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