### Article Processing

Article processing is initiated by calling `interpreter.process_article_new(story)`, where story is a `String`.

The steps are as follows:

1. The story string is cleaned to deal with some formatting errors such as lack of spacing between numbers and text:

    ```
    story = self.cleanup(story)
    ```
2. We initialize an empty array for keeping track of encountered reports:

    ```
    processed_reports = []
    ```
3. Convert the story into a Spacy `doc` object by running it through the NLP parser, and split it into sentences:

    ```
    story = self.nlp(story)
    sentences = list(story.sents)
    ```
4. Initialize two variables for keeping track of the most recently encountered dates and locations in the article:

    ```
    dates_memory = None
    locations_memory = None
    ```
5. Loop through each sentence, and attempt to extract a report using the `process_sentence_new` function:

    ```
    for sentence in sentences:
        reports = []
        reports = self.process_sentence_new(
                    sentence, dates_memory, locations_memory, story)
    ```
6. If the current sentence contains locations (independent of whether or not a report has been generated), then we should update the `locations_memory` variable:

    ```
    current_locations = self.extract_locations(sentence)
    if current_locations:
        locations_memory = current_locations
    ```
7. Similarly, if the sentence contains dates, then update the `dates_memory` variable:

    ```
    current_locations = self.extract_locations(sentence)
    if current_locations:
        locations_memory = current_locations
    ```
8. Add any extracted reports to the list of reports for the article:

    ````
    processed_reports.extend(reports)
    ```
9. When we are finished processing all of the sentences, return the list of unique reports:

    ```
    return list(set(processed_reports))
    ```


### Sentence Processing

Sentence processing is initiated by a call to:
````
process_sentence_new(sentence, dates_memory, locations_memory, story)
````

**Parameters:**
- sentence: the sentence to be processed, a Spacy `Span` object
- dates_memory: the most recently extracted dates from the article
- locations_memory: the most recently extracted locations from the article
- story: the article currently being processed, a Spacy `Doc`object

The steps for processing a sentence are:

1. Initialize a list for storing extracted reports:

    ````
    sentence_reports = []
    ````
2. Extract the main verbs from the sentence (using the Textacy library that provides a wrapper around Spacy along with many useful functions). Here we expect the verbs to correspond to desired reporting terms:

    ````
    main_verbs = textacy.spacy_utils.get_main_verbs_of_sent(sentence)
    ````
3. Loop through each verb, and determine whether or not it is relevant to human displacement, and whether it is a Structural or Person-related reporting term:

    ````
    for v in main_verbs:
        unit_type, verb_lemma = self.verb_relevance(v, story)
    ````
4. If the verb is determined to be relevant, initiate a branch search, based upon that verb to try and extract one or more reports:

    ````
    reports = self.branch_search_new(v, verb_lemma, unit_type, dates_memory, locations_memory,
                                     sentence, story)
    sentence_reports.extend(reports)
    ````
5. Once all of the verbs have been processed, return the list of extracted reports:


### Branch Processing


### Finding Reporting Terms


### Finding Reporting Units


### Quantity Extraction


### Date Extraction


### Location Extraction