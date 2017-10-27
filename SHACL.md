RDFUnit supports SHACL but not through the [Test-Generators & Patterns](Patterns-Generators) approach as it does for DSP and Resource Shapes.

Whenever RDFUnit tries to read the provided constraints, it searches for SHACL constraints as well and executes them along with the other type of constraints it may find (OWL-CWA, Schema.org, DSP, RS). 
RDFUnit reports all errors in the [Test-Driven Data Validation Ontology](http://rdfunit.aksw.org/ns/core#) -- that has greatly inspired the SHACL Validation Reporting vocabulary. 

If you want to get the [results](Results) back with the exact SHACL violation Reporting vocabulary, use `-r shacl -o ttl` in the command line.

RDFUnit has [very good coverage](https://github.com/AKSW/RDFUnit/issues/62) of SHACL-Core and SHACL-SPARQL.

Note that all supported SHACL constructs can be **executed directly on a SPARQL endpoint**, you **do not** need to have the dataset in memory in a Jena model.
You can also limit the execution in a specific graph (or a set of graphs). e.g. 
```
$ bin/rdfunit -s <shacl-doc1,shacl-doc2> -e http://ex.co/sparql \
              -g http://ex.co/g1,http://ex.co/g2 \
              -eu <endpoint-username> -ep <endpoint-password>
              [-r shacl -o ttl,html]
```
If you keep the shapes directly in your endpoint, RDFUnit can identify them automatically with e.g.
```
$ bin/rdfunit -g http://ex.co/g1,http://ex.co/g2 \
              -eu <endpoint-username> -ep <endpoint-password>
              [-r shacl -o ttl,html]
```

You can validate RDF files against SHACL definitions with
```
$ bin/rdfunit -d <rdf-doc> -s <shacl-doc1,shacl-doc2> [-r shacl -o ttl,html]
```
or again if the SHACL constraints are inside the file use
```
$ bin/rdfunit -d <rdf-doc> [-r shacl -o ttl,html]
```

