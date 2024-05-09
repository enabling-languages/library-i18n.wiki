# RDF 1.2: Internationalisation overview

<p align="center"><i class="status" style="color: red;">DRAFT</i></p>

*Based on information in current RDF 1.2 editor drafts.*

## Overview

An [RDF string](https://w3c.github.io/rdf-concepts/spec/#rdf-strings) is defined as "zero or more Unicode code points which are Unicode scalar values". Most RDF syntaxes require UTF-8 encoded Unicode strings, and use C style Unicode escapes `\uHHHH` or `\UHHHHHHHH`, where `H` is a hexadecimal digit. In theory, RDFXML can support additional encodings. 

Two RDF strings are considered identical if the consist of the same sequence of codepoints, i.e. a *case sensitive match* without canonical equivalence.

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

Bibliographic and authorities records use ISO-639-2/B to document language metadata, including the language of cataloguing, and the language of the resource. Potentially ISO-639-3 may be used for language metadata. Which would mean that *Bibframe* would be supporting two separate language tagging conventions: ISO-639-2/B or ISO-639-3 for metadata and BCP47 for language tagged literals.

__literal value:__

__Literal term equality:__

## N-Quads, N-Triples, TriG and Turtle

N-Quad, N-Triples, TriG and Turtle [RDF literals] can contain a LANG_DIR terminal matching a language tag and an optional base direction.

The language tag is preceded by an __at sign__, `@`, and if it includes a base direction, the language tag and base direction are separated by `--`.

Where:

```EBNF
LANG_DIR ::= '@' [a-zA-Z]+ ('-' [a-zA-Z0-9]+)* ('--' [a-zA-Z]+)?
```

In RDF 1.1 a LANGTAG terminal was used instead which only allowed the language tag to be specified, and not the direction.

## RDFXML syntax

On the other hand, An RDF file in XML uses the `xml:lang` attribute to [specify the language](https://w3c.github.io/rdf-xml/spec/#section-Syntax-languages).

Compare [N-Triples file](https://www.w3.org/TR/2004/REC-rdf-syntax-grammar-20040210/example08.nt):

```nt
<http://www.w3.org/TR/rdf-syntax-grammar> <http://purl.org/dc/elements/1.1/title> "RDF/XML Syntax Specification (Revised)" .
<http://www.w3.org/TR/rdf-syntax-grammar> <http://purl.org/dc/elements/1.1/title> "RDF/XML Syntax Specification (Revised)"@en .
<http://www.w3.org/TR/rdf-syntax-grammar> <http://purl.org/dc/elements/1.1/title> "RDF/XML Syntax Specification (Revised)"@en-us .
<http://example.org/buecher/baum> <http://purl.org/dc/elements/1.1/title> "Der Baum"@de .
<http://example.org/buecher/baum> <http://purl.org/dc/elements/1.1/description> "Das Buch ist au\u00DFergew\u00F6hnlich"@de .
<http://example.org/buecher/baum> <http://purl.org/dc/elements/1.1/title> "The Tree"@en .
```

to the corresponding file in [XML file](https://www.w3.org/TR/2004/REC-rdf-syntax-grammar-20040210/example08.rdf):

```xml
<rdf:RDF>
    <rdf:Description rdf:about="http://www.w3.org/TR/rdf-syntax-grammar">
        <dc:title>RDF/XML Syntax Specification (Revised)</dc:title>
        <dc:title xml:lang="en">RDF/XML Syntax Specification (Revised)</dc:title>
        <dc:title xml:lang="en-US">RDF/XML Syntax Specification (Revised)</dc:title>
    </rdf:Description>
    <rdf:Description rdf:about="http://example.org/buecher/baum" xml:lang="de">
        <dc:title>Der Baum</dc:title>
        <dc:description>Das Buch ist außergewöhnlich</dc:description>
        <dc:title xml:lang="en">The Tree</dc:title>
    </rdf:Description>
</rdf:RDF>
```

There is no mechanism in XML to indicate the direction of the contents of an XML element, nor does the RDF 1.2 XML syntax address direction.

Although, the *W3C Best Practices for XML Internationalization*, [Best Practice 2](https://www.w3.org/TR/xml-i18n-bp/#DevDir) provides guidance on defining markup to specify [text direction](https://www.w3.org/TR/2007/REC-its-20070403/#directionality), utilising [its:dir](https://www.w3.org/TR/2007/REC-its-20070403/#att.dir) attribute and [its:dirRule](https://www.w3.org/TR/2007/REC-its-20070403/#dirRule) element to specify directional markup. Although, it would need to be updated to include the more recent *bidirectional isolation*.

## Resources

* [Strings on the Web: Language and Direction Metadata](https://w3c.github.io/string-meta/)
* [Base direction](https://github.com/w3c/rdf-concepts/issues/9) #9
* [Add base direction as a fourth element of literals](https://github.com/w3c/rdf-concepts/pull/48) #48
* [Adequacy of base direction](https://github.com/w3c/rdf-concepts/issues/61) #61
* [Reconsider bidi tags?](https://github.com/w3c/rdf-concepts/issues/79) #79