## Overview

Uberon is represented using the Web Ontology Language (OWL), so any API that works with OWL will work for Uberon. In practical terms, this usually means the java [OWLAPI](https://github.com/owlcs/owlapi/) or some API layered on top of this such as [OWLTools](http://code.google.com/p/owltools), [The Brain](https://github.com/loopasam/Brain) or [Scowl](https://github.com/phenoscape/scowl).

OWL has a representation in RDF, so any RDF API will work, as will the query language SPARQL. However, for certain kinds of operations on Uberon, RDF can be quite a low level means of access

Often, knowing OWL or RDF is not enough in itself; it's necessary to know how Uberon models anatomy and corresponding metadata in OWL. For the most part, Uberon uses standard patterns as seen throughout the whole OBO Library, and in anatomical ontologies in particular. However, Uberon incorporates a number of advanced features not seen in other ontologies, the documentation on the [Uberon site](http://uberon.org) is intended to cover these cases, but documentation may not be complete so please contact us with any information.

If there is sufficient demand, we will also release Uberon in more developer-friendly formats such as JSON. We provide obo dumps of most artefacts as that is what many bioinformatics developers are used to.

## Public Web APIs

Note that it is useful to draw a distinction between APIs that provide access to the ontology itself vs those that allow access to the ontology plus some associated data.

Note that in many cases, the API may only provide access to some subset of the ontology - to ensure complete access, use the OWL from the Uberon site and a fully functioning OWL-DL Application Programmer Interface.

### OntoBee-SPARQL

 * http://sparql.hegroup.org/sparql

### SciGraph

TBD

### Monarch

TBD

### Phenoscape

 * http://rdf.phenoscape.org/

## Questions

Please use the [Uberon tracker](https://github.com/obophenotype/uberon/issues) for any issues or questions.