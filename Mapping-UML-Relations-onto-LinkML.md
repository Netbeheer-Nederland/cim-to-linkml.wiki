## Modeling Relationships in LinkML

The LinkML FAQ offers some good advice on how to represent/model relationships:
* [How do I represent relationships in LinkML?](https://linkml.io/linkml/faq/modeling.html#how-do-i-represent-relationships-in-linkml)
* [When two data classes are linked by a slot in one class definition, how is the reciprocal association expressed in LinkML?](https://linkml.io/linkml/faq/modeling.html#when-two-data-classes-are-linked-by-a-slot-in-one-class-definition-how-is-the-reciprocal-association-expressed-in-linkml)

Note:

> Relationships between classes can be defined in a few ways:
>
> * via slots that dictate the link via domain and range constraints.
> * via objects that capture the two objects and the relationship between those concepts.

Using the first approach, you cannot model relationships with arity larger than two. Also, you lose semantic information, namely all properties that regard the relationship itself (such as its name).

Furthermore it causes a limitation, albeit one that seems relatively obscure: it's not be possible to define two relationships between two classes using the same role names:

```
A - b --- R1 --- a - B
A - b --- R2 --- a - B
```

I think this is no problem however. We must be sure to detect this, pick the first (in deterministic order!) and log the situation and skips.

However, this modeling idiom also has benefits. It's a far simpler modeling idiom that makes more proper use of the LinkML metamodel. For example, the case could be made that using classes to represent relationships is semantically impure. Moreover, it likely has consequences for generators.

## Choice: Use Slots

To my knowledge it is safe to make the following assumptions about the CIM:

* there are only binary relations
* no relation has a name of importance (let alone a name at all)

Therefore, it makes sense to choose **modeling relations using the slot approach**.

## How the Mapping is Currently Done

#### Generalizations
First of all, generalizations are a special case, obviously mapping onto LinkML's `is_a`:

##### UML
```mermaid
classDiagram
    ACLineSegment <|-- ConductingEquipment
```

##### LinkML
```yaml
classes:
  ACLineSegment:
    is_a: Conductor
```

#### Others

I'm not currently distinguishing between other relation types, such as associatin, aggregation and dependency. If this becomes important for some reason in the future, we might need to revisit how we model relationships in the first place (see info above).

I'm also not considering direction currently.

##### UML

```mermaid
classDiagram
    AssetInfo "PowerSystemResources [0..1]" -- "[0..*] AssetDatasheet" PowerSystemResource
```

##### LinkML
```yaml
classes:
  AssetInfo:
    attributes:
      PowerSystemResources:
        range: PowerSystemResource
        required: false
        multivalued: true
  PowerSystemResource:
    attributes:
      AssetDatasheet:
        range: AssetInfo
        required: false
        multivalued: false
```

