### Which branch to use
Use the `operational` branch if you only want to use the code and don't make contributions.

### Notes on Java version

! requires Java 8 (due to Stanford CoreNLP - v3.5.0: 2014-10-31	Upgrade to Java 1.8; add annotators for dependency parsing, relation extraction)

for Java 7 use Stanford CoreNLP v3.4.1:2014-08-27 Spanish models added. Last version to support Java 6 and Java 7.

**update**: the methods that made use of Java 8 were commented out -> <code>string lexicalize_parse_tree(1:string tree)</code>

### Jars to add

* libthrift (tested with libthrift-0.9.2.jar)
* log4j (tested with log4j-1.2.17.jar)
* slf4j-api (tested with slf4j-api-1.7.7.jar)
* stanford-corenlp-models (tested with stanford-corenlp-3.5.0-models.jar)
* stanford-corenlp (tested with stanford-corenlp-3.5.0.jar)

### Using Thrift

Step 1: edit the thrift file to add additional methods

<code> corenlp.thrift </code>

Step 2: generate code in a language based on the thrift file 

<code> thrift --gen <language> <Thrift filename> </code>

Step 3: start the server (in the scripts folder)

<code> start_server.sh <port> <heapsize> <config file> </code>

### In IntelliJ IDEA

Open the project from the pom.xml file

### Using Maven

Compile <code>mvn package</code>

### Using Gradle

Compile <code> ./gradlew </code>

### Releasing

* "git hf release" as normal - the build needs to be triggered manually
* update pip version in requirements.txt of corenlp
* updated version number in stack json for corenlp to download jar
* check s3 permissions of file in s3://artifacts.knowsis.com