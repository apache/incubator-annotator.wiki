The foundation laid by Annotator.js, the Open Annotation Community Group, the Web Annotation Working Group, and their surrounding communities has generated increasing interest in Web Annotation tooling (on and off the Web). Apache Annotator appears in this timeline now to provide "minimal effort" integration for the core components of Web Annotation. Below is a **proposed** plan for building off that foundation and history and toward a diverse world of implementations and usage scenarios.

Please send your feedback to the developer mailing list! We'd love to hear from you!

### Web Annotation in the Browser

#### Phase 0

**annotation.js ** - parses and manipulates a [Web Annotation Data Model JSON-LD document](https://www.w3.org/TR/annotation-model/)

*   provides minimal interface for reading and manipulating the JSON-LD
*   uses selector.js and resource.js helper libraries

**selector.js** - manipulates [Web Annotation Selectors](https://www.w3.org/TR/annotation-model/#selectors) and their connection/relationship to the DOM

*    wraps [Randall Leeds](https://github.com/tilgovi) [`dom-anchor*` libraries](https://github.com/tilgovi?utf8=%E2%9C%93&tab=repositories&q=dom-anchor&type=&language=) in a single interface
*   can return DOM Range(s) based on contained Selectors
*   can add alternate Selectors
*   can determine if Selector is "orphaned" (unable to be re-anchored)
*   can return [Web Annotation Fragment Identifiers](http://w3c.github.io/web-annotation/selector-note/#frags)

<!-- (this is no longer discussed?)
**resource.js** - parses and manipulates External and [Specific Resource](https://www.w3.org/TR/annotation-model/#specific-resources) data

*   utility for building and managing Web Resource (external or specific) related information
*   works for generating both Target and Body data
-->

#### Phase **1**

...build tools for managing a collection of annotations relating to a document; anchoring all at once or sequentially, efficiently re-anchoring them when the document changes, etc.

...build utilities for other parts of the Web Annotation spec, such as State, Style, Choice, List, Composite, etc.


### Web Annotation on the Server

Examine list of available [Web Annotation Protocol](https://www.w3.org/TR/annotation-protocol/) Servers mentioned in the [Proposal](https://github.com/apache/incubator-annotator/wiki/Proposal). Pick one. Iterate.

#### Web Annotation Elsewhere

Utilities and tools for working with Web Annotation data wherever people find it or want to put it.

*   email?
*   phones?
*   encoded in HTML? EPUB?
*   extracted from PDFs?
