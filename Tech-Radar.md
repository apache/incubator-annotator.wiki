Some existing or proposed browser APIs, web standards, modules, or other resources that could be useful for Apache Annotator, in combination with it, or for other annotation-related projects and purposes.


### Annotation formats

See [[Annotation Formats]].


### Annotation software/projects

See [[Other Web Annotation Projects]].


### Potentially useful JS&TS packages

See [Relevant TS&JS modules](Relevant-TS&JS-modules).


### Text Fragments

[Text Fragments](https://wicg.github.io/ScrollToTextFragment/) (previously “ScrollToTextFragment”); implemented in Chrome/Edge/Opera/… (see [caniuse](https://caniuse.com/#feat=url-scroll-to-text-fragment)).
And also in a homemade [TypeScript implementation & polyfill](https://code.treora.com/gerben/text-fragments-ts).

`#:~:text=[prefix-,]textStart[,textEnd][,-suffix]`

Defines a URL fragment syntax similar to the WA Model’s [TextQuoteSelector](https://www.w3.org/TR/2017/REC-annotation-model-20170223/#text-quote-selector) (or a RangeSelector containing TextQuoteSelectors):

*(see [issue #60](https://github.com/apache/incubator-annotator/issues/60))*

Note that the ‘fragment directive’ introduced here (with the `:~:` seperator) could find uses beyond the `:~:text=…` fragment; e.g. mapping WA Selectors to URL fragments (like [in the Selectors&States note](https://www.w3.org/TR/2017/NOTE-selectors-states-20170223/#frags)).


### Intl.Segmenter

<https://github.com/tc39/proposal-intl-segmenter>: Proposal for Unicode-aware text segmentation (finding word boundaries) in Javascript.

*(see [issue #55](https://github.com/apache/incubator-annotator/issues/55))*


### ARIA / Accessible annotations

- ~~https://w3c.github.io/annotation-aria/~~
- https://github.com/aleventhal/aria-annotations#readme
- https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Annotations
- https://github.com/w3c/aria/issues/749

Possibly also usable internally, to keep track of highlights and annotation bodies.

*(see [issue #53](https://github.com/apache/incubator-annotator/issues/53#issue-480190244), [#45](https://github.com/apache/incubator-annotator/issues/45))*


### Intersection Observer

<https://www.w3.org/TR/intersection-observer/>

One use case: “Calculating element visibility” → helpful for lazy loading/anchoring/highlighting

*(see [issue #47](https://github.com/apache/incubator-annotator/issues/47#issuecomment-638946715), [#78](https://github.com/apache/incubator-annotator/issues/78))*

### CSS custom highlight API

https://www.w3.org/TR/css-highlight-api-1/ “a mechanism for styling arbitrary ranges of a document identified by script.”
*(see [issue #54](https://github.com/apache/incubator-annotator/issues/54))*
https://developer.mozilla.org/en-US/docs/Web/API/CSS_Custom_Highlight_API

Could replace, or be used in, our `highlightText()` function; using `<mark>` elements could become a fallback. See [comment on issue #135](https://github.com/apache/incubator-annotator/pull/135#issuecomment-2081254311)

```
// CSS
:root::highlight(example-highlight) {
  background-color: yellow;
}
// JS
const range = matchAnnotation(…);
CSS.highlights.add(new Highlight("example-highlight", range));
```

### Highlight API



### WorkerDOM

“The same DOM API and Frameworks you know, but in a Web Worker.” (work in progress)

*from [issue #49](https://github.com/apache/incubator-annotator/issues/49):*

> [WorkerDOM](https://github.com/ampproject/worker-dom#workerdom) is part of the growing list of [AMP Project](https://github.com/ampproject/) open source and potentially standardized outputs.
> 
> This one in particular could be useful for highlighting implementations:
> 
> > Use Cases:
> >
> > 1. Embedded content from a third party living side by side with first party code.
> > 2. Mitigation of expensive rendering for content not requiring synchronous updates to user actions.
> > 3. Retaining main thread availablity for high priority updates by async updating elsewhere in a document.
