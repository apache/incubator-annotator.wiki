With Web Annotation systems, we often talk about at least three different aspects:
1. Managing annotations: finding, obtaining, storing, publishing.
2. (De)referencing selectors:
  - Describing a specific segment of a document to refer to it unambiguously, thus creating a [selector](https://www.w3.org/TR/annotation-model/#selectors).
  - Anchoring a selector on a given document, to find back the segment it points to.
3. The human interface design for viewing and creating annotations.

These can be considered as orthogonal problems, asking for orthogonal solutions. 

## Referencing/Dereferencing selectors

This project initially focusses on the second aspect, referencing & dereferencing. Correspondingly, it provides functions of two types:

```
anchorSelector({document, selector}) => segment

createSelector({document, segment}) => selector
```

In the case of an HTML DOM, a `segment` corresponds to a [`Range`](https://developer.mozilla.org/en-US/docs/Web/API/Range) object.
**Question**: Should this be a list of Ranges, or an object that can be converted into Range(s) (`anchorSelector(args).toRange()`)? Do we want to plan ahead for e.g. a composite selector that targets both a piece of text and some pixels inside an image?

There are two 'magic' functions, that do a best-effort job to handle any type of selectors and content type. Depending on these types, they invoke different functions to find/describe the segment in the DOM. For more control, these functions can also be called directly, e.g.:
```
anchorTextQuoteSelector({document, selector}) => segment
```

Selectors can refine other selectors, and anchoring can thus also be performed within a segment of a document:
```
anchorTextQuoteSelector({document, selector, segment}) => segment
```

**Q**: Do we want more complexity here, to allow for e.g. backtracking when a refinement cannot anchor?

**Q**: @tilgovi: Didn't we come up with some beautiful abstraction, a bit like middleware/monoids/something? Is that relevant here?

**Q**: How do we run createSelector with more control? E.g. preferences for robustness vs conciseness?


## Specific Resources(?)

- Converting a SpecificResource to a URL with fragment identifier, and vice versa.
```
urlToSpecificResource({url}) => specificResource

specificResourceToUrl({specificResource}) => url
```
**Q**: or do we rather have this convert between selector and fragId? That gets a bit weird when both selectors and states are to be supported; given a fragId, it would have to return a SelectorOrState object; and given a selectorOrState it would have to guess from its `type` which one it is (unless we make separate functions: `selectorToFragId`, `stateToFragId`).
