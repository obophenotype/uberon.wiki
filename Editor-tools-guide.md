This page describes some of the tools used to edit generate parts of the ontology and keep them in sync with external resources.

## Ontology Editing

For editing we use a mixture of emacs (for editing the core module) and Protege (for editing the phenoscape-ext.owl extension).

The original version of Uberon was developed using OBO-Edit, but we no longer use this for editing.

 * [Protege 4](http://protege.stanford.edu/)
    * [OBO Plugins](http://wiki.geneontology.org/index.php/Ontology_editor_plugins)
 * Emacs
    * [obo-mode.el](https://sourceforge.net/p/geneontology/svn/HEAD/tree/go-dev/trunk/obo-mode.el)
 * [OBO-Edit](http://oboedit.org)

## Ontology Alignment and Text Processing

Historically we have used blipkit for text processing

 * [blipkit](http://blipkit.org)
    * Obol
    * metadata_nlp

These are all controlled by the Makefile in the Uberon directory

 * Makefile





