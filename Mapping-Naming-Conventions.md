# Names are kept as-is

LinkML suggests adhering to a Python-like naming convention, and I've noticed that some generators do not like it when names don't conform to that standard.

However, **there are important reasons to keep the names as-is from the source CIM UML model**.

## Reasons

#### Meaningful capitalization.
Capitalization can matter to the semantic meaning of a term. For example, the unit symbol enumeration value `y` means a different thing than `Y`, and they are part of the same `UnitSymbol` enumeration class.

Altering these names is therefore simply not an option at all, since meaning may be lost and name clashes will occur.

#### Rely on names given by experts.
The CIM has been carefully crafted by domain experts throughout the decades. It is wise to rely on their expertise and not deviate at your owk risk.

#### Converting camel case to snake case is ambiguous.
For example, if I encode "d per y period"  as `dPerYPeriod` in camel case, it seems obvious I should convert this to `d_per_y_period` and not to `d_per_yperiod`. However, taking the example of "design location CUs", encoded as `DesignLocationCUs` in camel case, following the same logic this would yield `design_location_c_us` in camel case, which would be wrong, since "CU" is an acronym that needs to stay one word, making `design_location_cus` the preferred conversion to snake case.

Since such uppercase acronyms are quite commonly used in the CIM model, we cannot work around this ambiguity and only heuristic approaches could be used, which is not a great idea.

## Challenges

The only issue that can sometimes arise is that generators don't (properly or at all) convert names to a valid or conventional form with respect to the target schema.

For example, if I have a slot named `PowerSystemResource` with range `PowerSystemResource`, the generator `gen-pydantic` will create a field `PowerSystemResource: PowerSystemResource`, causing an invalid Pydantic schema since field names and their type hints aren't allowed to be named equally.

Such bugs or inaccuracies can turn up from time to time, so it may make sense to convert names to a safer form that is least likely to cause issues with generators.

### How to deal with these challenges.

LinkML generators already take their responsibility in mapping names to names which are valid and conformant with respect to the physical language. So, if problems arise due to the naming our LinkML schema, the generator in question apparently does not do the name conversion properly so this preferably involves enhancing the generator code.

Another option is to transform the LinkML schema such that it has the desired names just-in-time, right before you generate the physical schema from it. Tools such as `yq` and [`linkml-transformer`](https://github.com/linkml/linkml-transformer) could be considered.