# Requirements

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
