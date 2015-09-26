# RDFUnit as a Library

RDFUnit is already integrated in different software stacks:
* [DataID Validator](https://github.com/dbpedia/dataId/tree/master/validator) ([demo](http://dataid.dbpedia.org/validator/), [sample data](https://github.com/dbpedia/dataId/tree/master/dataId_example_files))
* [NLP2RDF Validator](https://github.com/NLP2RDF/software/tree/master/java-maven/implementation/validator) (demo, sample data)

The easiest way to use RDFUnit for predefined configuration is through the [RDFUnitStaticWrapper](https://github.com/AKSW/RDFUnit/blob/master/rdfunit-validate/src/main/java/org/aksw/rdfunit/validate/wrappers/RDFUnitStaticWrapper.java).
In the `rdfunit-examples` module there are a few running examples

Modules:
 * `rdfunit-core` provides the core RDFUnit functionality
 * `rdfunit-manual-tests` contains community-provided tests cases that can be reused for specific ontologies / datasets. For example it provides SKOS tests, not defined in the SKOS rdfs definitions.
 * `rdfunit-validate` is a wrapper module used to CLI support and a simple web service
 * `rdfunit-junit` provides a custom RDFUnit-JUnit runner that can ease RDF unit testing 
 * `rdfunit-webdemo` is the code used to create http://rdfunit.aksw.org/demo/