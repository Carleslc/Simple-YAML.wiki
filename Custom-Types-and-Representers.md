SnakeYAML uses three objects to convert between Java and YAML. You can extend each of them, and pass them to the [implementation](YAML-Implementations):

- The **representer** decides how each Java object is written.
- The **constructor** creates the Java objects when reading.
- The **resolver** decides the type of a value without quotes: whether `8080` is a number, `on` is a boolean, and so on.

For your own classes, [Object Serialization](Object-Serialization) is easier. Use this page for classes that you can't modify, or to change how the file looks.

All the SnakeYAML classes in these examples are in `org.simpleyaml.configuration.implementation.snakeyaml.lib`. See [Configuring SnakeYAML](YAML-Implementations#configuring-snakeyaml).

## Writing a type as a string

By default, a type that is not supported, such as `UUID`, is written with the name of its class. The file can't be loaded again, because that is not allowed for security (`Global tag is not allowed`).

Add a representer to write it as a string:

```java
import org.simpleyaml.configuration.implementation.snakeyaml.SnakeYamlRepresenter;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.DumperOptions;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.nodes.Tag;

import java.time.LocalDate;
import java.util.UUID;

public class StringRepresenter extends SnakeYamlRepresenter {

    public StringRepresenter(DumperOptions dumperOptions) {
        super(dumperOptions);
        this.representers.put(UUID.class, value -> representScalar(Tag.STR, value.toString()));
        this.representers.put(LocalDate.class, value -> representScalar(Tag.STR, value.toString()));
    }
}
```

```java
StringRepresenter representer = new StringRepresenter(new DumperOptions());

YamlFile yamlFile = new YamlFile(new SimpleYamlImplementation(representer));
yamlFile.setConfigurationFile("config.yml");

yamlFile.set("id", UUID.fromString("123e4567-e89b-12d3-a456-426614174000"));
yamlFile.set("birthday", LocalDate.of(1990, 5, 17));
```

```yaml
id: 123e4567-e89b-12d3-a456-426614174000
birthday: '1990-05-17'
```

When you load the file they are strings, so convert them back when you read them:

```java
UUID id = UUID.fromString(yamlFile.getString("id"));
LocalDate birthday = LocalDate.parse(yamlFile.getString("birthday"));
```

`representers` is for a specific class. To include its subclasses, or the implementations of an interface, use `multiRepresenters`.

## Reading a type directly

If you want `get` to return the object, write the value with a tag of your own, and add a constructor for that tag. A tag is a name that starts with `!` and goes before the value.

```java
import org.simpleyaml.configuration.implementation.SimpleYamlImplementation;
import org.simpleyaml.configuration.implementation.snakeyaml.SnakeYamlConstructor;
import org.simpleyaml.configuration.implementation.snakeyaml.SnakeYamlRepresenter;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.DumperOptions;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.LoaderOptions;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.constructor.AbstractConstruct;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.nodes.Node;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.nodes.ScalarNode;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.nodes.Tag;

import java.time.Duration;

public class DurationYaml extends SimpleYamlImplementation {

    private static final Tag DURATION = new Tag("!duration");

    public DurationYaml() {
        super(new DurationConstructor(), new DurationRepresenter());
    }

    private static class DurationRepresenter extends SnakeYamlRepresenter {

        DurationRepresenter() {
            super(new DumperOptions());
            this.representers.put(Duration.class, value -> representScalar(DURATION, value.toString()));
        }
    }

    private static class DurationConstructor extends SnakeYamlConstructor {

        DurationConstructor() {
            super(new LoaderOptions());
            this.yamlConstructors.put(DURATION, new AbstractConstruct() {
                @Override
                public Object construct(Node node) {
                    return Duration.parse(constructScalar((ScalarNode) node));
                }
            });
        }
    }
}
```

```yaml
timeout: !duration PT30S
```

```java
YamlFile yamlFile = new YamlFile(new DurationYaml());
yamlFile.setConfigurationFile("config.yml");
yamlFile.load();

Duration timeout = yamlFile.getObject("timeout", Duration.class);
System.out.println(timeout.getSeconds());

yamlFile.set("interval", Duration.ofMinutes(5));
```

```text
30
```

```yaml
timeout: !duration 'PT30S'
interval: !duration 'PT5M'
```

## Lists in one line

Lists are written with one element per line. To write them as `[a, b, c]`, change their flow style:

```java
import org.simpleyaml.configuration.implementation.snakeyaml.SnakeYamlRepresenter;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.DumperOptions;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.nodes.Node;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.nodes.Tag;

public class FlowListRepresenter extends SnakeYamlRepresenter {

    public FlowListRepresenter(DumperOptions dumperOptions) {
        super(dumperOptions);
    }

    @Override
    protected Node representSequence(Tag tag, Iterable<?> sequence, DumperOptions.FlowStyle flowStyle) {
        return super.representSequence(tag, sequence, DumperOptions.FlowStyle.FLOW);
    }
}
```

```java
YamlFile yamlFile = new YamlFile(new SimpleYamlImplementation(new FlowListRepresenter(new DumperOptions())));

yamlFile.path("levels").set(Arrays.asList(1, 5, 10)).comment("Levels with a reward");
yamlFile.set("worlds", Arrays.asList("overworld", "nether"));
```

```yaml
# Levels with a reward
levels: [1, 5, 10]
worlds: [overworld, nether]
```

The elements of these lists can't have their own comments.

## Numeric keys without quotes

Keys that look like numbers are written with quotes, because they are strings. This representer removes them:

```java
import org.simpleyaml.configuration.implementation.snakeyaml.SnakeYamlRepresenter;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.DumperOptions;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.nodes.MappingNode;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.nodes.Node;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.nodes.NodeTuple;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.nodes.ScalarNode;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.nodes.Tag;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;

public class NumericKeyRepresenter extends SnakeYamlRepresenter {

    public NumericKeyRepresenter(DumperOptions dumperOptions) {
        super(dumperOptions);
    }

    @Override
    protected Node representMapping(Tag tag, Map<?, ?> mapping, DumperOptions.FlowStyle flowStyle) {
        MappingNode node = (MappingNode) super.representMapping(tag, mapping, flowStyle);
        List<NodeTuple> entries = new ArrayList<>();
        for (NodeTuple entry : node.getValue()) {
            entries.add(new NodeTuple(withoutQuotes(entry.getKeyNode()), entry.getValueNode()));
        }
        node.setValue(entries);
        return node;
    }

    private static Node withoutQuotes(Node key) {
        if (key instanceof ScalarNode) {
            String name = ((ScalarNode) key).getValue();
            if (name.matches("0|[1-9][0-9]*")) { // not 010, which would be read as 8
                return new ScalarNode(Tag.INT, name, null, null, DumperOptions.ScalarStyle.PLAIN);
            }
        }
        return key;
    }
}
```

```java
YamlFile yamlFile = new YamlFile(new SimpleYamlImplementation(new NumericKeyRepresenter(new DumperOptions())));

yamlFile.set("users.192230467519512576.xp", 100);
yamlFile.set("users.010.xp", 5);
```

```yaml
users:
  192230467519512576:
    xp: 100
  '010':
    xp: 5
```

You read them with the same path as before, because Simple-YAML converts all the keys to strings when it loads the file.

## Changing how plain values are read

With YAML 1.1, `12:30` is a number, and `on` and `yes` are booleans ([more examples](Values#yaml-values-that-may-surprise-you)). With a custom resolver, you can read them as text. This one only accepts `true` and `false` as booleans, and numbers in base 10:

```java
import org.simpleyaml.configuration.implementation.snakeyaml.lib.nodes.Tag;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.resolver.Resolver;

import java.util.regex.Pattern;

public class SimpleResolver extends Resolver {

    private static final Pattern BOOLEAN = Pattern.compile("true|True|TRUE|false|False|FALSE");
    private static final Pattern INTEGER = Pattern.compile("[-+]?(?:0|[1-9][0-9]*)");
    private static final Pattern DECIMAL = Pattern.compile("[-+]?(?:0|[1-9][0-9]*)\\.[0-9]+(?:[eE][-+]?[0-9]+)?");

    @Override
    protected void addImplicitResolvers() {
        // Type, pattern of the whole value, and characters it can start with
        addImplicitResolver(Tag.BOOL, BOOLEAN, "tTfF");
        addImplicitResolver(Tag.INT, INTEGER, "-+0123456789");
        addImplicitResolver(Tag.FLOAT, DECIMAL, "-+0123456789");
        addImplicitResolver(Tag.NULL, NULL, "~nN\0");
        addImplicitResolver(Tag.NULL, EMPTY, null);
        addImplicitResolver(Tag.MERGE, MERGE, "<");
        // Without Tag.TIMESTAMP, dates are also read as text
    }
}
```

```yaml
opening: 12:30
mode: on
birthday: 2020-07-04
code: 010
port: 8080
ratio: 0.75
debug: true
```

```java
YamlFile yamlFile = new YamlFile(new SimpleYamlImplementation(
        new SnakeYamlConstructor(new LoaderOptions()),
        new SnakeYamlRepresenter(new DumperOptions()),
        new SimpleResolver()
));
yamlFile.setConfigurationFile("config.yml");
yamlFile.load();

yamlFile.getValues(false).forEach((key, value) -> {
    System.out.println(key + ": " + value + " (" + value.getClass().getSimpleName() + ")");
});
```

```text
opening: 12:30 (String)
mode: on (String)
birthday: 2020-07-04 (String)
code: 010 (String)
port: 8080 (Integer)
ratio: 0.75 (Double)
debug: true (Boolean)
```

When you save the file, these strings are written without quotes, because they are not needed with this resolver. Other programs with the usual rules of YAML 1.1 would read them as numbers or booleans.

---

Next: [Other File Formats](Other-File-Formats)
