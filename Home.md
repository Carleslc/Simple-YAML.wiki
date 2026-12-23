Simple-YAML is a Java library to create, read and update YAML configuration files. It keeps the comments of your files, and it can also write them from code.

```java
YamlFile yamlFile = new YamlFile("config.yml");
yamlFile.createOrLoadWithComments();

yamlFile.path("server").comment("Connection settings")
        .addDefault("host", "localhost")
        .addDefault("port", 8080);

yamlFile.save();

String host = yamlFile.getString("server.host");
int port = yamlFile.getInt("server.port");
```

_config.yml_

```yaml
# Connection settings
server:
  host: localhost
  port: 8080
```

If the user changes `port` in the file, the next run reads the new value and leaves the rest of the file as it was.

## Where to start

**New to the library?** Read these in order. They cover what most configuration files need.

1. [Installation](Installation): add the dependency with Maven, Gradle or a jar.
2. [Getting Started](Getting-Started): create, load, read and save your first file.
3. [Paths and Sections](Paths-and-Sections): reach nested values with `a.b.c`.
4. [Values](Values): typed getters, enums, dates and YAML values that may surprise you.
5. [Lists](Lists): read, change and index list elements.
6. [Default Values](Default-Values): fill in what is missing without overwriting the user's changes.
7. [Comments](Comments): block and side comments, header and footer.

**Writing a real configuration?** These are the patterns and format options you will use the most.

- [Path Builder](Path-Builder): set values, defaults and comments together, without repeating paths.
- [Recipes](Recipes): configuration classes, default files inside the jar, reloading, migrations and more.
- [Comment Formatting](Comment-Formatting): blank lines, prefixes, borders and your own formats.
- [Quote Styles](Quote-Styles): plain, single, double, literal and folded values.
- [Options](Options): indentation, encoding, path separator, line width and limits.

**Need something custom?** These pages go below the surface.

- [Object Serialization](Object-Serialization): save and load your own classes.
- [YAML Implementations](YAML-Implementations): configure SnakeYAML, switch implementation or write your own.
- [Custom Types and Representers](Custom-Types-and-Representers): control how each type is written and read.
- [Other File Formats](Other-File-Formats): use the configuration API without YAML.

**Something is not working?** See [Troubleshooting](Troubleshooting). If you are upgrading from an older version, see [Version History](Version-History).

## Other resources

- Javadoc: [Simple-Yaml](https://carleslc.me/Simple-YAML/doc/Simple-Yaml/) and [Simple-Configuration](https://carleslc.me/Simple-YAML/doc/Simple-Configuration/)
- [Runnable examples](https://github.com/Carleslc/Simple-YAML/tree/master/Simple-Yaml/src/test/java/org/simpleyaml/examples) and the [files they generate](https://github.com/Carleslc/Simple-YAML/tree/master/Simple-Yaml/src/test/resources)
- [Releases](https://github.com/Carleslc/Simple-YAML/releases) and [issues](https://github.com/Carleslc/Simple-YAML/issues)

The examples in this wiki were tested with version 1.8.9. Most of them leave out the imports and the handling of `IOException`.
