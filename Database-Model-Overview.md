The model for storing and interacting with data is based on the following core classes:

+ Article
+ Content
+ Report
+ Location

### Article

The `Article` class is for working with articles, likely initially provided as URLs. An `Article` has the following attributes:
- url
- domain
- status (i.e., New, Processing, Processed etc.)
- title
- publication_date
- authors
- language (two letter code)
- relevance (True or False depending on the result of classification)
- reliability (Not currently used; the idea is to score articles depending on source, number of agreeing articles etc)

#### Relationships
 An Article can have:
- Content
- Reports
- One or more categories (implemented using the class `ArticleCategory`)

### Content

`Content` is used for storing article contents, and has attributes:
- retrieval_date
- content (the article body)
- content_type (i.e. text, video etc.)

### Report

Each `Article` can have multiple `Reports`depending on what is extracted by the Interpreter. The core attributes are:
- event_term (i.e. Evacuated, Displaced etc.)
- subject_term (People or Households)
- quantity
- tag_locations (a json object (as string) containing the locations in the text of the different terms; for visualization using Displacy)
- accuracy (Not currently used; the idea is to be able to score extracted reports for accuracy)
- analyzer (Not currently used)
- analysis_date

Additionally, each report can have multiple `Locations` as well `datespans` (that give the time-frame of the report).

### Location

Each `Location` has attributes:
- description (the specific locations encountered in the text)
- city (city name if appropriate)
- subdivision (subdivision name i.e. province or state, if appropriate)
- country code*
- latlong (string representation of latitude and longitude coordinates if found)

*Note that all countries and their respective ISO codes are stored separately using the `Country` class.