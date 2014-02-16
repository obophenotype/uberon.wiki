Like most anatomy ontologies, Uberon uses OWL to encode relationships between structures, providing a formal interpretation that can be reasoned over. For example, the axiom

```
Class: autopod
SubClassOf: part_of some limb
```

Means that *every* instance of an `autopod` (i.e. hand or foot) is part of a limb.

This OWL interpretation lacks a temporal component. How are we to interpret these axioms in a dynamic, developmental context?

We desire to have an interpretation consistent with the original [Relations Ontology Paper](http://genomebiology.com/2005/6/5/R46), i.e. if an autopod exists at a particular time _t_, then there *must* exist a limb such that the autopod is part of this limb at _t_.