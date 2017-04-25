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
