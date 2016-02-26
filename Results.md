# Results / Execution Types

At the moment, RDFUnit provides flexible execution option that deliver different types of results.
The easiest way to see them is to try them out. Use `-r status | aggregate | rlog | extended` (`aggregate` is the default) from command line to enable them. 

Use `-o` option to save in different formats. In addition to all RDF serializations we support html (default). You can also request multiple serializations on the same execution e.g. `-o html,ttl`

### StatusTestCaseResult

use `-r status` in CLI to enable. Reports just Success / Fail pre test case reports.

### AggregatedTestCaseResult

use `-r aggregate` (default) in CLI to enable. Extends `StatusTestCaseResult` and adds error counts and prevalence.

### Shacl

use `-r shacl` in CLI to enable. Reports violations as defined in SHACL

### Shacl - simplified

use `-r shacl-lite` in CLI to enable. Reports violations as defined in SHACL but without additional error metadata such as sh:subject, sh:object and annotation variables.

### extendedTestCaseResult (deprecated)

use `-r extended` in CLI to enable. Extends `RlogTestCaseResult` and adds aditional annotations on each result.

### RlogTestCaseResult (deprecated)

use `-r rlog` in CLI to enable. Reports individual erroneous resources (can be many per test case).

### extendedTestCaseResult (deprecated)

use `-r extended` in CLI to enable. Extends `RlogTestCaseResult` and adds aditional annotations on each result.