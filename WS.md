# RDFUnit as a Web Service

The RDFUnit web service uses the exact same arguments as the CLI. To run it from maven just run
```
# from root folder
mvn -pl rdfunit-validate -am clean install jetty:run

# or
mvn clean install
cd rdfunit-validate
mvn jetty:run
```
to deploy it in a server as war
```
# from root folder
mvn -pl rdfunit-validate -am clean install package

# or
mvn clean install
cd rdfunit-validate
mvn package
```
copy the `war` file from `rdfunit-validate/target/` folder