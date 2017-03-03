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
5. Loop through each sentence, and attempt to extract a report using the [`process_sentence_new`](#sentence-processing) function:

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
3. Loop through each verb, and determine whether or not it is [relevant](#determining-verb-relevance) to human displacement, and whether it is a Structural or Person-related reporting term:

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

    ````
    return sentence_reports
    ````

### Determining Verb Relevance

During sentence processing, each verb is tested for relevance to human displacement:
````
verb_relevance(verb, story)
````

**Parameters:**
- verb: the verb being tested, a Spacy `Token` object
- story: the article currently being processed, a Spacy `Doc`object

The steps for determining verb relevance are:

1. Start by looking for the case where the verb is relevant to both Structural or Person reporting terms:

    ````
    if verb.lemma_ in self.joint_term_lemmas:
        return self.structure_unit_lemmas + self.person_unit_lemmas, Fact(verb, verb, verb.lemma_, "term")
    ```

2. Otherwise look for the general case where the verb is equivalent to a Structural reporting term:

    ````
    elif verb.lemma_ in self.structure_term_lemmas:
        return self.structure_unit_lemmas, verb.lemma_
    ```
    Here we return the structural unit lemmas to indicate that we should attempt to extract a report based on
    structural rather than person-related terms

3. Similarly, look for the general case where the verb is equivalent to a Person reporting term:

    ````
    elif verb.lemma_ in self.person_term_lemmas:
        return self.person_unit_lemmas, verb.lemma_
    ```

The should cover the majority of the cases that we are looking for, however there are also some special cases that need to be taken into account and tested for individually.

**Case 1: Phrases of the form 'leaving' + reporting term, i.e. 'leaving 60 people homeless'**

1. Test for presence of 'leave' as a main verb:

    ````
    elif verb.lemma_ == 'leave':
    ````

2. Identify the children of the verb via the parse tree:

    ````
    children = verb.children
    ````
3. Cycle through the children and try and identify an object by looking at dependencies for Direct Objects or Object Predicates:

    ````
    obj_predicate = None
        for child in children:
            if child.dep_ in ('oprd', 'dobj'):
                obj_predicate = child
    ````
4. If the obj_predicate exists, then use tests similar to above to determine if it is relevant to Structural or Person-related reporting terms:

    ````
    if obj_predicate.lemma_ in self.structure_term_lemmas:
        return self.structure_unit_lemmas, 'leave ' + obj_predicate.lemma_
    elif obj_predicate.lemma_ in self.person_term_lemmas:
        return self.person_unit_lemmas, 'leave ' + obj_predicate.lemma_
    ````

**Case 2: People or structures being "affected" by specific events**

1. Test for presence of 'affect' as a main verb, and look in the article for key phrases relating to desired events:

    ````
    verb.lemma_ == 'affect' and self.article_relevance(article):
    ````

2. If both conditions are met, return a combination of structural and person-related reporting units:

    ````
    return self.structure_unit_lemmas + self.person_unit_lemmas, verb.lemma_
    ````

**Case 3: Phrases of the form 'feared' + reporting term, i.e. '100 homes are feared damaged'**

1. Test for presence of 'fear' or 'assume' as a main verb:

    ````
    elif verb.lemma_ in ('fear', 'assume'):
    ````

2. Look at the main object of the verb, and compare it structural and person-related units:

    ````
    verb_objects = textacy.spacy_utils.get_objects_of_verb(verb)
        if verb_objects:
            verb_object = verb_objects[0]
                if verb_object.lemma_ in self.person_term_lemmas:
                    return self.person_unit_lemmas, verb.lemma_ + " " + verb_object.text
                elif verb_object.lemma_ in self.structure_term_lemmas:
                    return self.structure_unit_lemmas, verb.lemma_ + " " + verb_object.text
    ```

**Case 4: Phrases of the form 'claimed XXX lives'**

1. Look to see if 'claim' is the main verb and life or lives its direct object:

    ````
    elif verb.lemma_ == 'claim':
        dobjects = [v.text for v in textacy.spacy_utils.get_objects_of_verb(verb)]
            if 'lives' in dobjects:
                return self.person_unit_lemmas, verb.lemma_ + " " + "lives"
    ````