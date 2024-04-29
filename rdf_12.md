# RDF 1.2: Internationalisation overview

__*Based on current editor drafts*__

An [RDF string](https://w3c.github.io/rdf-concepts/spec/#rdf-strings) is defined as "zero or more Unicode code points which are Unicode scalar values".

Two RDF strings are considered identical if the consist of the same sequence of codepoints.

RDF 1.2 extends the definition of a [literal]((https://w3c.github.io/rdf-concepts/spec/#section-Graph-Literal)). In RDF 1.2 a literal can have two to four elements:

1. a lexical form
2. a datatype IRI
3. a BCP47 language tag
4. a base direction for the lexical form of the literal

A literal must have the first two elements, while a *language-tagged string* has the first three elements and doesn't have a base direction.

The concept of *directional language-tagged string* is new to RDF 1.2, where a literal has both the third (language tag) and forth (base direction) elements.
