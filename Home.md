# Home: Jackson XML databind Wiki

This is the home page for "jackson-xml-databind" project. The main deliverable of the project is a jar that contains extension to [[Jackson | http://wiki.fasterxml.com/JacksonHome]] JSON library, to extend it so that it can bind XML to POJOs (and vice versa), instead of using JSON.

## Basic usage:

Intended usage is by instantiating 'com.fasterxml.jackson.xml.XmlMapper', and using it just like standard Jackson 'ObjectMapper' -- the difference being that instead of JSON, external data format is XML. That is:

    import com.fasterxml.jackson.xml.XmlMapper;

    ObjectMapper mapper = new XmlMapper();

For most usage that is all there is!

Note that underlying `JsonParser` and `JsonGenerator` instances are specific subtypes as well (`FromXmlParser`, `ToXmlGenerator`), but usually you don't have to worry about this.

## Documentation:

* 0.6.1: [[JavaDoc | http://fasterxml.github.com/jackson-xml-databind/javadoc/0.6.1/]]
* 0.5.3: [[JavaDoc | http://fasterxml.github.com/jackson-xml-databind/javadoc/0.5.3/]]

## Downloads:

* 0.6.1: [[jar | http://repo2.maven.org/maven2/com/fasterxml/jackson-xml-databind/0.6.1/jackson-xml-databind-0.6.1.jar]]
* 0.6.0: [[jar | http://repo2.maven.org/maven2/com/fasterxml/jackson-xml-databind/0.6.0/jackson-xml-databind-0.6.0.jar]]
* 0.5.3: [[jar | http://repo2.maven.org/maven2/com/fasterxml/jackson-xml-databind/0.5.3/jackson-xml-databind-0.5.3.jar]]
