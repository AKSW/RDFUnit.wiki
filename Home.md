Welcome to the RDFUnit suite wiki!

RDFUnit uses a test-driven approach for testing RDF. For details on our methodology take a look at our [homepage](http://rdfunit.aksw.org).

RDFUnit is implemented on top of the [Test-Driven Data Validation Ontology](http://rdfunit.aksw.org/ns/core#) and designed to read and produce RDF that complies to that ontology only.
The main components that RDFUnit reads are 
[TestCases (manual & automatic), TestSuites](https://github.com/AKSW/RDFUnit/wiki/TestCases), 
[Patterns & TestAutoGenerators](https://github.com/AKSW/RDFUnit/wiki/Patterns-Generators). 
RDFUnit also strictly defines the results of a TestSuite execution along with [different levels of result granularity](https://github.com/AKSW/RDFUnit/wiki/Results).

### Basic usage

See [RDFUnit from Command Line](https://github.com/AKSW/RDFUnit/wiki/CLI) for (a lot more) more options but the simplest setting is as follows:

```console
$ bin/rdfunit -d <local-or-remote-location-URI>
```

What RDFUnit will do is:

1. Get statistics about all properties & classes in the dataset
1. Get the namespaces out of them and try to dereference all that exist in [LOV](http://lov.okfn.org)
1. Run our [Test Generators](https://github.com/AKSW/RDFUnit/wiki/Patterns-Generators) on the schemas and generate RDFUnit Test cases
1. Run the RDFUnit test cases on the dataset
1. You get a results report in html (by default) but you can request it in [RDF](http://rdfunit.aksw.org/ns/core#) or even multiple serializations with e.g.  `-o html,turtle,jsonld`

You can also run:
```console
$ bin/rdfunit -d <dataset-uri> -s <schema1,schema2,schema3,...>
```

Where you define your own schemas and we pick up from step 3. You can also use prefixes directly (e.g. `-s foaf,skos`) we can get everything that is defined in [LOV](http://lov.okfn.org).

#####  Publications
If you want to cite RDFUnit our main publication is 
> [Test-driven evaluation of linked data quality](http://www.bibsonomy.org/bibtex/2c20a805b339de9ea8c0bc54865ba4be6/aksw). Dimitris Kontokostas, Patrick Westphal, Sören Auer, Sebastian Hellmann, Jens Lehmann, Roland Cornelissen, and Amrapali J. Zaveri in Proceedings of the 23rd International Conference on World Wide Web. ([pdf](http://svn.aksw.org/papers/2014/WWW_Databugger/public.pdf))

See http://rdfunit.aksw.org for a full list of publications