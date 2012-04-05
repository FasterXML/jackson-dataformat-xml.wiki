# Home: Jackson XML databind Wiki

This is the home page for "jackson-xml-databind" project. The main deliverable of the project is a jar that contains extension to [[Jackson | http://wiki.fasterxml.com/JacksonHome]] JSON library, to extend it so that it can bind XML to POJOs (and vice versa), instead of using JSON.

## Basic usage:

Intended usage is by instantiating 'com.fasterxml.jackson.xml.XmlMapper', and using it just like standard Jackson 'ObjectMapper' -- the difference being that instead of JSON, external data format is XML. That is:

    import com.fasterxml.jackson.xml.XmlMapper;

    ObjectMapper mapper = new XmlMapper();

For most usage that is all there is!

Note that underlying `JsonParser` and `JsonGenerator` instances are specific subtypes as well (`FromXmlParser`, `ToXmlGenerator`), but usually you don't have to worry about this.

## Documentation:

* 2.0.0: [[JavaDoc | http://fasterxml.github.com/jackson-xml-databind/javadoc/2.0.0/]]

## Downloads:

* 2.0.0: [[jar | http://repo2.maven.org/maven2/com/fasterxml/jackson/jackson-dataformat/jackson-dataformat-xml/2.0.0/jackson-dataformat-xml-2.0.0.jar]]
