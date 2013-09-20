Status: [intermediate draft](http://purl.org/spar/pso/intermediate-draft)

Authors and contributors:

 * Chris Mungall (author)

Date: 2013

Document Type: metadata_description


## Summary

This article describes the documentation system used by
Uberon. The article is itself a component of the system.

Documenting design patters is a core part of Uberon. We aim to have a
system whereby the documentation is tighly integrated with the
ontology itself.

## System

We use the github wiki system to create articles describimg some
aspect of the ontology, or its usage or design.

The URL for the wiki is here:

https://github.com/obophenotype/uberon/wiki/

We prefer to use PURLs for articles - this allows the links to be
permanent independent of the underlying document management system.

Each document is stored in markdown ".md" format, and can be edited
via the github web interface or by checking out the files from github
and editing locally.

For now every article should be linked from the [Manual](Manual) - in future this may be automated.

## Automatic content generation

One goal of this system to is have automated agents adding and repairing articles.

Each ontology term mentioned in an article should be linked to its purl. If a term is enclosed in backticks (e.g. `foo`) then an agent should replace this with a link to the purl (not yet implemented).

Also, if an ontology class references an article, then the reverse link should be added to the article (TODO).

Certain kinds of articles can be generated automatically from queries. E.g. lists of all bones.

## Connecting articles to ontology elements

Each article can be referenced multiple times in the main ontology, in
different ways.

Sometimes a class may point to an article - for example, if an
ontology class implements a certain design pattern or template
described in an article, then a 'implements design pattern' annotation
property connects the two.

Sometimes it may be more appropriate to link an axiom annotation to an
article.

## Referencing external sources

It is not always appropriate to cram everything into a single article.
The documents in this system aim to be reasonably minimal, with a
"seeAlso" section providing links to more detailed discursive
articles. These links out could be to googledocs, spreadsheets,
ontogenesis articles, textbooks, etc.

## Document Metamodel

We are experimenting with modeling the documentation directly in RDF
and having them available as part of the ontology. This metamodel is
described in [metamodel](Documentation-metamodel).

Note that the current wiki was derived from this metamodel - see [issue 301](https://github.com/obophenotype/uberon/issues/301) for history
