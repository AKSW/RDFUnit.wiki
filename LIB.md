# RDFUnit as a Library

RDFUnit is already integrated in different software stacks:
* [DataID Validator](https://github.com/dbpedia/dataId/tree/master/validator) ([demo](http://dataid.dbpedia.org/validator/), [sample data](https://github.com/dbpedia/dataId/tree/master/dataId_example_files))
* [NLP2RDF Validator](https://github.com/NLP2RDF/software/tree/master/java-maven/implementation/validator) (demo, sample data)

The easiest way to use RDFUnit for predefined configuration is through the [RDFUnitStaticWrapper](https://github.com/AKSW/RDFUnit/blob/master/rdfunit-validate/src/main/java/org/aksw/rdfunit/validate/wrappers/RDFUnitStaticWrapper.java).

The Wrapper needs to be initialized on startup (e.g. [1](https://github.com/NLP2RDF/software/blob/master/java-maven/implementation/validator/src/main/java/org/nlp2rdf/implementation/validator/ValidateCLI.java#L35), [2](https://github.com/dbpedia/dataId/blob/master/validator/src/main/java/org/dbpedia/dataid/validator/DataIDValidatorWS.java#L30)) and afterwards call `RDFUnitStaticWrapper.validate()` as many times you want (e.g. [3](https://github.com/NLP2RDF/software/blob/master/java-maven/implementation/validator/src/main/java/org/nlp2rdf/implementation/validator/ValidateCLI.java#L35), [4](https://github.com/dbpedia/dataId/blob/master/validator/src/main/java/org/dbpedia/dataid/validator/DataIDValidatorWS.java#L94)).

The `rdfunit-core` module is designed as a library that you can use for more advanced options and `rdfunit-validate` module defines more high level validation options.