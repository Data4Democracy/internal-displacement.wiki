### Introduction

The `Fact` class is used as a wrapper around elements found during report extraction, and is implemented in `extracted_report.py`.

A `Fact` can be initialized by:

````
def __init__(self, token, full_span=None, lemma_=None, fact_type=None, start_offset=0)
````

### Attributes

#### token

The underlying Spacy token for the element. For example, this might be "people", "homeless", "1,790" etc.

#### full_span (default None)

In some cases, the specific element may be specified by more than one word, for example "left homeless". In this case, a Spacy Span object is passed as an argument.

#### lemma_ (default None)

The lemma of the underlying Spacy token.

#### fact_type (default None)

The type of fact encountered: "term", "unit", "quantity" or "loc"

#### fact_type (default None)

The type of fact encountered: "term", "unit", "quantity" or "loc"

#### start_offset (default 0)

This is used for identifying element locations within the original article. If a sentence is re-parsed using Spacy, then token indices will be reset to 0, and hence an offset needs to be used to translate back to the location in the original article.

#### text

The string representation of the token or tokens comprising the element.

#### start_idx

The start index of the token or tokens comprising the element. This takes into account the start_offset.

#### end_idx

The end index of the token or tokens comprising the element. This is defined as `start_idx + token_length`