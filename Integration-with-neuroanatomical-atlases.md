
## Augmentation using Allen Brain Atlas

The following is taken from the [Uberon paper](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3334586/), and is stil current:

We downloaded the OWL version of the Allen Brain Atlas (ABA) and aligned it using the methods described above. We took advantage of the fact that the ABA, like most atlases, provides a non-overlapping parcellation, and derived spatial disjointness axioms to add to Uberon.

The ABA is a partonomy that is represented in OWL as a subclass hierarchy. For every axiom in ABA of the form A DisjointWith B, we derived an axiom (part_of some A') DisjointWith (part_of some B'), where A' and B' are the Uberon equivalents of A and B. We represented this in the ontology using the spatially_disjoint_from shortcut relation (see below). For example, ABA contains the axiom:

```
ABA:HPF DisjointWith ABA:Isocortex
```

We used this to derive an axiom:

```
(part_of some UBERON:0002421) DisjointWith (part_of some UBERON:0001950)
```

where UBERON:0002421 has the label 'hippocampal formation' and UBERON:0001959 has the label 'neocortex'.

These axioms were used to detect problems in Uberon, some of which could be traced back to source ontologies -- see, for example, [This item](https://sourceforge.net/tracker/?func=detail&aid = 3291162&group_id=76834&atid=1205376)