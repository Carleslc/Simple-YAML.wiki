Simple-YAML has two parts. The **configuration** has your values, paths, defaults and options. The **implementation** converts them to YAML and back. You can configure the implementation, change it for another one, or write your own.

You don't need any of this for a normal configuration file.

## Available implementations

Both of them use SnakeYAML. They differ in how they handle comments.

| | [`SimpleYamlImplementation`](https://carleslc.me/Simple-YAML/doc/Simple-Yaml/org/simpleyaml/configuration/implementation/SimpleYamlImplementation.html) | [`SnakeYamlImplementation`](https://carleslc.me/Simple-YAML/doc/Simple-Yaml/org/simpleyaml/configuration/implementation/snakeyaml/SnakeYamlImplementation.html) |
|---|---|---|
| Used by default in | `YamlFile` | `YamlConfiguration` |
| Comments | Parser of Simple-YAML | Parser of SnakeYAML |
| Best for | Keeping the file as the user wrote it | Working with the low-level API of SnakeYAML, comments included |

`SimpleYamlImplementation` is the recommended one. `SnakeYamlImplementation` moves some comments when it saves the file. For example, with this file:

```yaml
worlds:
  # The main world
  - overworld
  - nether

name: Simple
```

`SimpleYamlImplementation` writes it exactly the same, and `SnakeYamlImplementation` writes the comment after the dash:

```java
YamlFile yamlFile = new YamlFile(new SnakeYamlImplementation());
yamlFile.setConfigurationFile("config.yml");

yamlFile.loadWithComments();
yamlFile.save();
```

```yaml
worlds:
  - # The main world
    overworld
  - nether

name: Simple
```

There are more examples of the differences in [`YamlImplementationTest`](https://github.com/Carleslc/Simple-YAML/blob/master/Simple-Yaml/src/test/java/org/simpleyaml/configuration/implementation/YamlImplementationTest.java).

## Choosing the implementation

Pass it to the constructor and set the file later, as in the previous example, or change it with `setImplementation`:

```java
YamlFile yamlFile = new YamlFile("config.yml");
yamlFile.setImplementation(new SnakeYamlImplementation());
```

Do it before loading the file or adding comments, because the comments are stored in the implementation. For the same reason, **create a new implementation for each file**. If two files share one, their options and comments are mixed.

## Configuring SnakeYAML

The implementation gives you access to the SnakeYAML objects:

```java
SnakeYamlImplementation implementation = (SnakeYamlImplementation) yamlFile.getImplementation();

DumperOptions dumperOptions = implementation.getDumperOptions(); // how to write
LoaderOptions loaderOptions = implementation.getLoaderOptions(); // how to read
Yaml yaml = implementation.getYaml();                            // the SnakeYAML API
```

`SimpleYamlImplementation` extends `SnakeYamlImplementation`, so this works for both of them.

Import these classes from `org.simpleyaml.configuration.implementation.snakeyaml.lib`, **not** from `org.yaml.snakeyaml`. They are a copy of SnakeYAML inside Simple-YAML, to avoid conflicts with other versions. The rest is the same, so you can follow the documentation of [SnakeYAML](https://codeberg.org/snakeyaml/snakeyaml/wiki/Documentation).

Some options are set again from `yamlFile.options()` each time you load or save: the indentation, the flow style, the default quote style, and whether to use comments. Change those in `yamlFile.options()`. To change the ones that are not there, override `configure`, as in the next section.

## A reusable configuration

If you use the same options in several files, extend the implementation and override `configure`. It's called before loading and saving.

```java
import org.simpleyaml.configuration.file.YamlConfigurationOptions;
import org.simpleyaml.configuration.implementation.SimpleYamlImplementation;
import org.simpleyaml.configuration.implementation.api.QuoteStyle;

public class MyYaml extends SimpleYamlImplementation {

    @Override
    public void configure(YamlConfigurationOptions options) {
        options.indentList(0);
        options.quoteStyleDefaults().setQuoteStyle(String.class, QuoteStyle.DOUBLE);

        super.configure(options); // applies the options to SnakeYAML

        getDumperOptions().setSplitLines(false);
    }
}
```

```java
YamlFile yamlFile = new YamlFile(new MyYaml());
yamlFile.setConfigurationFile("config.yml");

yamlFile.set("message", "Hello");
yamlFile.set("worlds", Arrays.asList("overworld", "nether"));
```

```yaml
message: "Hello"
worlds:
- overworld
- nether
```

Call `super.configure(options)` after changing `options`, and before changing the options of SnakeYAML.

The implementation is also the place for a [custom representer, constructor or resolver](Custom-Types-and-Representers).

## Writing your own implementation

To use another YAML library, implement [`YamlImplementation`](https://carleslc.me/Simple-YAML/doc/Simple-Yaml/org/simpleyaml/configuration/implementation/api/YamlImplementation.html). It has three methods: `load`, `dump` and `configure`.

This example uses the original SnakeYAML, for instance if you need a specific version of it. With other libraries it's similar, as most of them can convert YAML to a `Map` and back.

```java
import org.simpleyaml.configuration.ConfigurationSection;
import org.simpleyaml.configuration.file.YamlConfigurationOptions;
import org.simpleyaml.configuration.implementation.api.QuoteValue;
import org.simpleyaml.configuration.implementation.api.YamlImplementation;
import org.simpleyaml.exceptions.InvalidConfigurationException;
import org.simpleyaml.utils.SectionUtils;
import org.yaml.snakeyaml.DumperOptions;
import org.yaml.snakeyaml.LoaderOptions;
import org.yaml.snakeyaml.Yaml;
import org.yaml.snakeyaml.constructor.SafeConstructor;
import org.yaml.snakeyaml.error.YAMLException;

import java.io.IOException;
import java.io.Reader;
import java.io.Writer;
import java.util.LinkedHashMap;
import java.util.Map;

public class OtherYamlImplementation implements YamlImplementation {

    private final DumperOptions dumperOptions = new DumperOptions();

    @Override
    public void configure(YamlConfigurationOptions options) {
        dumperOptions.setDefaultFlowStyle(DumperOptions.FlowStyle.BLOCK);
        dumperOptions.setIndent(options.indent());
    }

    @Override
    public void load(Reader reader, ConfigurationSection section) throws IOException {
        try (Reader input = reader) {
            Object values = new Yaml(new SafeConstructor(new LoaderOptions())).load(input);
            if (values instanceof Map) {
                SectionUtils.convertMapsToSections((Map<?, ?>) values, section);
            } else if (values != null) {
                throw new InvalidConfigurationException("Top level is not a Map.");
            }
        } catch (YAMLException e) {
            throw new InvalidConfigurationException(e);
        }
    }

    @Override
    public void dump(Writer writer, ConfigurationSection section) {
        Map<String, Object> values = toMap(section);
        if (!values.isEmpty()) {
            new Yaml(dumperOptions).dump(values, writer);
        }
    }

    private static Map<String, Object> toMap(ConfigurationSection section) {
        Map<String, Object> map = new LinkedHashMap<>();
        section.getValues(false).forEach((key, value) -> {
            if (value instanceof ConfigurationSection) {
                map.put(key, toMap((ConfigurationSection) value));
            } else if (value instanceof QuoteValue) {
                map.put(key, ((QuoteValue<?>) value).getValue()); // ignores the quote style
            } else {
                map.put(key, value);
            }
        });
        return map;
    }
}
```

```java
YamlFile yamlFile = new YamlFile(new OtherYamlImplementation());

yamlFile.loadFromString("server:\n  port: 8080\n");
yamlFile.addDefault("server.host", "localhost");
```

```yaml
server:
  host: localhost
  port: 8080
```

Paths, defaults, lists and typed getters work the same with any implementation. The features that depend on how the YAML is written are up to you: quote styles, serializable objects and comments.

To support comments, extend [`YamlImplementationCommentable`](https://carleslc.me/Simple-YAML/doc/Simple-Yaml/org/simpleyaml/configuration/implementation/api/YamlImplementationCommentable.html). It keeps the comments of each path in a `YamlCommentMapper`. With an implementation that doesn't extend it, `setComment` does nothing and `getComment` returns `null`. The header is still written.

---

Next: [Custom Types and Representers](Custom-Types-and-Representers)
