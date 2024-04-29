# RDF 1.2: Internationalisation overview

__*Based on current editor drafts*__

## Overview

An [RDF string](https://w3c.github.io/rdf-concepts/spec/#rdf-strings) is defined as "zero or more Unicode code points which are Unicode scalar values". Two RDF strings are considered identical if the consist of the same sequence of codepoints, i.e. a *case sensitive match* without canonical equivalence.

Since canonical equivalence isn't considered within the context of strings being identical, normalisation will need to be considered at the point of generation and ingestion.

RDF 1.2 extends the definition of a [literal]((https://w3c.github.io/rdf-concepts/spec/#section-Graph-Literal)). In RDF 1.2 a literal can have two to four elements:

1. a lexical form
2. a datatype IRI
3. a BCP47 language tag
4. a base direction for the lexical form of the literal

A literal must have the first two elements, while a *language-tagged string* has the first three elements and doesn't have a base direction.

The concept of *directional language-tagged string* is new to RDF 1.2, where a literal has both the third (language tag) and fourth (base direction) elements.

Since direction is the overall direction of a string, care needs to be given to strings that contain more than one directional run.

The _base direction_ can be used to indicate the [initial text direction](https://w3c.github.io/rdf-concepts/spec/#section-text-direction) of text when converted to a markup language supporting rendering of bidirectional text.

__literal value:__

__Literal term equality:__

## Resources

1. [RDF 1.2 Concepts and Abstract Syntax](https://w3c.github.io/rdf-concepts/spec/)
