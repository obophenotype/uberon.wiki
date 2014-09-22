Hidden GCIs are a common design pattern in Uberon.

## What are hidden GCIs?

From [the OWLAPI docs](http://owlapi.sourceforge.net/javadoc/org/semanticweb/owlapi/metrics/HiddenGCICount.html)

    A GCI is regarded to be a "hidden" GCI if it is essentially introduce via an equivalent class axiom and a subclass axioms where the LHS of the subclass axiom is nameed. For example, A equivalentTo p some C, A subClassOf B results in a "hidden" GCI.

An Uberon example"

    'pedal digit bone' = bone and part_of some 'pedal digit'
    'pedal digit bone' SubClassOf part_of some 'pedal digit skeleton'

## Examples

 * [Skeleton-partonomy-Design-Pattern](Skeleton-partonomy-Design-Pattern)