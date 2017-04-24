### Overview

Report Extraction is based on a mixture of hand-crafted rules as well as machine learning models.

The rest of this document contains:

1. A short description of the hand-crafted rule approach
2. A short description of the specific approach for extracting each element (Reporting Unit, Reporting Term, Quantity and Location).
3. Specific modifications or decisions taken to adapt the broader approach to the competition guidelines


### 1. Hand Crafted Rules

Based on numerous reviewed examples from the URLs provided for the competition, a number of rules were constructed to try and extract all possible reports of displacement events, capturing all of the different encountered ways of referencing displaced persons.

In general, a given article is split into sentences and each sentence is reviewed in turn in order to find a relevant reporting term and unit along with the right relationship between them.

The reporting terms typically are identified as being verbs within the sentence, and reporting units can either be subjects or objects of these verbs, although numerous 'special cases' exist.

The reporting terms and units that are used for this approach are provided as arguments to the `Interpreter` (`*_reporting_terms` and `*_reporting_units`).

A report is defined to exist within a sentence if the Interpeter is able to find a term and unit along with a relationship between them based on the parse tree and parts of speech tags (this is the minimum requirement for extracting a report; the quantity, location and date elements are optional).

The Quantity is extracted (where possible) by extracting all number-like entities within the sentence and then choosing the most likely one based upon their relationships to the underlying reporting term.
