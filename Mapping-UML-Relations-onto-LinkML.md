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

However, it also has benefits. It's a far simpler modeling idiom that makes more proper use of the LinkML metamodel. For example, the case could be made that using classes to represent relationships is semantically impure. Moreover, it likely has consequences for generators.

## Choice

To my knowledge it is safe to make the following assumptions about the CIM:

* there are only binary relations
* no relation has a name of importance (let alone a name at all)

Therefore, it makes sense to choose **modeling relations using the slot approach**.



