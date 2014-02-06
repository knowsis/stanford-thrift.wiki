## Requirements

I'm not entirely sure what JAR's are provided with Thrift and which aren't, so basically I recommend installing things in this order, one at a time, and seeing what you're missing.

* JDK >= 1.6
* The latest version of [Apache Thrift](http://thrift.apache.org/)
* [Apache Log4J](http://logging.apache.org/log4j/2.x/)
* The latest version of [Stanford CoreNLP](http://nlp.stanford.edu/software/corenlp.shtml), plus the [Stanford Parser](http://nlp.stanford.edu/software/lex-parser.shtml) if the model you want to use isn't bundled with CoreNLP
* The following from the [Apache Commons](http://commons.apache.org/):
  * Codec
  * Lang
  * Logging
* [Apache HTTPClient and HTTPCore](http://hc.apache.org/)
* [JUnit](http://junit.org/)
* servlet-api-*.jar  (Provided by Tomcat?)
* [SLF4J](http://www.slf4j.org/)

## Running a Server

If you're not interested in contributing any code to this project and simply want to use it, clone this project's `operational` branch.

Take a look at the file `scripts/start_server.sh` and the example config file `scripts/config`.

## Interacting with a Server

Once the server is running, make note of where it is, server name and port.  Then feel free to play around with any of the examples in `scripts`.  They're in Python, at the moment, but the calls to the Thrift server should be equivalent in any language.