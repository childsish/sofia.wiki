Entity attributes
=================

Attributes are key-value pairs that describe entity types. They are instanced to each [solution](Solution). They can be defined on both provided entities and requested entities both by the user or as part of a [step](Step) definition.

Provided entity attributes
--------------------------

When defining a provided entity, users can specify attributes that describe that entity such as what source the gene identifier comes from (eg. gene_id=ncbi) or what style the chromosome identifier uses (eg. chromosome_id=ucsc)

Requested entity attributes
---------------------------

When defining a requested entity, users can also specify what attributes the requested entity should have. Currently, this can force an entity conversion if the expected entity may not be desirable (eg. gene_id=hugo). In future, it may also be used to provide parameters to [steps](Step), but this needs to be discussed as it could greatly hinder expression.

Discussion
----------

### Persistent vs. consumable attributes

* Do we need to define two types of attributes? It adds to the noise but may allow more expressive workflow templates.