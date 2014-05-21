# Home: Jackson XML databind Wiki

This is the home page for "jackson-xml-databind" project. The main deliverable of the project is a jar that contains extension to [[Jackson | http://wiki.fasterxml.com/JacksonHome]] JSON library, to extend it so that it can bind XML to POJOs (and vice versa), instead of using JSON.

## Basic usage:

Intended usage is by instantiating 'com.fasterxml.jackson.xml.XmlMapper', and using it just like standard Jackson 'ObjectMapper' -- the difference being that instead of JSON, external data format is XML. That is:

    import com.fasterxml.jackson.xml.XmlMapper;

    ObjectMapper mapper = new XmlMapper();

For most usage that is all there is!

One alternative is that if you need to change some configuration, you may need to first configure module, then construct mapper:

    JacksonXmlModule module = new JacksonXmlModule();
    // to default to using "unwrapped" Lists:
    module.setDefaultUseWrapper(false);
    XmlMapper xmlMapper = new XmlMapper(module);

Note that underlying `JsonParser` and `JsonGenerator` instances are specific subtypes as well (`FromXmlParser`, `ToXmlGenerator`), but usually you don't have to worry about this.

## Documentation:

### Javadocs

* [[2.3.x | http://FasterXML.github.com/jackson-dataformat-xml/javadoc/2.3.0/]]
* [[2.2.x | http://FasterXML.github.com/jackson-dataformat-xml/javadoc/2.2.0/]]
* [[2.1.x | http://FasterXML.github.com/jackson-dataformat-xml/javadoc/2.1.1/]]
* [[2.0.x | http://FasterXML.github.com/jackson-dataformat-xml/javadoc/2.0.5/]]

## Downloads:

Note: only needed if using a build system that requires local jars; otherwise you can just use Maven repository.

* 2.3.3: [[jar | http://repo2.maven.org/maven2/com/fasterxml/jackson/dataformat/jackson-dataformat-xml/2.3.3/jackson-dataformat-xml-2.3.3.jar]] (2014)
* 2.2.3: [[jar | http://repo2.maven.org/maven2/com/fasterxml/jackson/dataformat/jackson-dataformat-xml/2.2.3/jackson-dataformat-xml-2.2.3.jar]] (22-Apr-2013)
* 2.1.3: [[jar | http://repo2.maven.org/maven2/com/fasterxml/jackson/dataformat/jackson-dataformat-xml/2.1.3/jackson-dataformat-xml-2.1.3.jar]] (19-Jan-2013)
* 2.0.5: [[jar | http://repo2.maven.org/maven2/com/fasterxml/jackson/dataformat/jackson-dataformat-xml/2.0.5/jackson-dataformat-xml-2.0.5.jar]] (05-Sep-2012)
