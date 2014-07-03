### Data folder structure

the `data` folder consists of the following folders:
* `results` stores the results of the evaluation in RDF
* `tests` stores the test cases along with a cache of the schema source in turtle
    * `Schema` holds the automatically generated test cases are stored
    * `EnrichedSchema` holds the automatically generated test cases from an enriched schema
    * `Manual` here we define the manual test cases for a source. Note that a source can be either a schema or a dataset and we use their URI to destinguish them.
