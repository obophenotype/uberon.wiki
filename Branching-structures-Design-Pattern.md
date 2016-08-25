# Representation of paired structures

 * Status: Early draft
 * Document Type: ontology_design_pattern

## Abstract

Many anatomical structures form branching or networked structures:
arteries, veins, nerves, the pulmonary tract and other branches off
the main gut tract. Sometimes there is confusion as to whether a term
"X nerve" refers to an entire branching tree or to the main trunk of
that tree.

This design pattern is designed for structures in animals. It is also
suitable for actual branches in plants, as well as geographical
entities such as rivers. Indeed much of the terminology is shared
between these domains ("tributaries" etc).

## Background: Relations in RO

Note: new relations added in [v2016-08-24 of RO](http://purl.obolibrary.org/obo/ro/releases/2016-08-24/ro.owl)

Hierarchy:

 * [RO:0002375](http://purl.obolibrary.org/obo/RO_0002375) ! in branching relationship with  
   * [RO:0002252](http://purl.obolibrary.org/obo/RO_0002252) ! connecting branch of  
   * [RO:0002253](http://purl.obolibrary.org/obo/RO_0002253) ! has connecting branch  
   * [RO:0002377](http://purl.obolibrary.org/obo/RO_0002377) ! distributary of
      * [RO:0002378](http://purl.obolibrary.org/obo/RO_0002378) ! anabranch of  
   * [RO:0002380](http://purl.obolibrary.org/obo/RO_0002380) ! branching part of  
   * [RO:0002381](http://purl.obolibrary.org/obo/RO_0002381) ! main stem of  
   * [RO:0002569](http://purl.obolibrary.org/obo/RO_0002569) ! has branching part  

Visual depiction of formal representation:

![branching-part-of](http://purl.obolibrary.org/obo/ro/docs/branching_part_of.png)

Note: documentation is ongoing

## Background: Representation of branching structures in FMA

See [#170](https://github.com/obophenotype/uberon/issues/170)

# Representation in uberon

TODO


