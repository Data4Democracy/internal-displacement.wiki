### URL Processing Pipeline

### Overview

The URL Processing Pipeline performs the following steps:

 1. Create: Upon receiving an article, add it to the database and set the status to be 'New'
 2. Parse: Attempt to retrieve the article and parse the response
 3. Check Language: If article parsing is successful, check that it is an English-language article
 4. Classify: Classify the article
 5. Extract Reports: If the article is deemed relevant, extract likely reports of displacement including:
    * Reporting Unit (People or Households)
    * Reporting Term (i.e. Evacuated, Displaced etc.)
    * Quantity (the quantity of people or households affected)
    * Locations (all relevant locations found in the article)
 6. Get Dates: Extract dates from the article to determine the appropriate time-frame of the displacement events

### Implementation

The Pipeline is implemented via the `Pipeline` class.

When initializing a `Pipeline` object, three separate objects are required:

#### 1. Session 

The `Session` is for interacting with the Database.

We use SqlAlchemy and a PostgreSQL database.

#### 2. Scraper

The `Scraper` class implements all of the necessary functionality for opening and parsing URLs and PDFs.

#### 3. Interpreter

The `Interpreter` is where all of the heavy lifting takes place, and this class all of the functions for:

- Classifying articles
- Extracting Reports
- Identifying locations along with their latitude & longitude coordinates

When the `Interpreter` is initialized, the following arguments are required:

1. `nlp`- A Spacy object (with English language models loaded) for core NLP processing
2. `person_reporting_terms` - An array containing desired reporting terms of interest relating to People (i.e., displaced, evacuated etc.)
3. `structure_reporting_terms` - An array containing desired reporting terms of interest relating to Structures (i.e., destroyed, damaged etc.)
4. `person_reporting_units` - An array containing desired reporting units of interest relating to People (i.e., people, children, individuals, villagers etc.)
5. `structure_reporting_units` - An array containing desired reporting units of interest relating to Structures (i.e., houses, homes, apartments etc.)
6. `model_path` and `encoder_path` - Links to pre-trained model for classification
