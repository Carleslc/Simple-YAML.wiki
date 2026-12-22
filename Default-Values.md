Default values are used when the file does not have a value. They are the usual way to create a configuration file the first time, and to add new options in later versions of your program without touching what the user changed.

## Adding defaults

```yaml
server:
  port: 9000
```

```java
yamlFile.addDefault("server.host", "localhost");
yamlFile.addDefault("server.port", 8080);

System.out.println(yamlFile.getString("server.host"));
System.out.println(yamlFile.getInt("server.port"));
```

```text
localhost
9000
```

The user had set `port`, so the default is ignored. `host` was missing, so it is added to the file when you save:

```yaml
server:
  host: localhost
  port: 9000
```

The keys with defaults are written first, in the order you add them, followed by the rest of the keys of the file.

Call `addDefault` every time your program starts, after creating the `YamlFile`. It does not matter if you do it before or after loading.

## `addDefault`, `set` or a default in the getter?

| | Overwrites the user's value | Written to the file |
|---|---|---|
| `addDefault("port", 8080)` | No | Yes, if missing |
| `set("port", 8080)` | Yes | Yes |
| `getInt("port", 8080)` | No | No |

The value passed to the getter has priority over `addDefault`, so don't mix them for the same path. If you have added a default, call the getter without a second argument.

## Many defaults at once

You can keep your defaults in another configuration and use it as the source:

```java
YamlConfiguration defaults = new YamlConfiguration();
defaults.set("server.host", "localhost");
defaults.set("server.port", 8080);

yamlFile.setDefaults(defaults);
```

```yaml
server:
  host: localhost
  port: 8080
```

`setDefaults` replaces the defaults you had. `addDefaults` adds them to the existing ones, and also accepts a `Map` with paths and values.

### Defaults from a file in your jar

It's easier to maintain the default configuration as a real YAML file among the resources of your project:

```yaml
server:
  host: localhost
  port: 8080
```

```yaml
server:
  port: 9000
```

```java
YamlFile defaults = YamlFile.loadConfiguration(() -> MyApp.class.getResourceAsStream("/defaults.yml"));

YamlFile yamlFile = new YamlFile("config.yml");
yamlFile.createOrLoadWithComments();
yamlFile.setDefaults(defaults);
yamlFile.save();
```

```yaml
server:
  host: localhost
  port: 9000
```

The defaults provide values, not comments. To bring the comments too, see [A default file with comments](Recipes#a-default-file-with-comments).

## Quote style of a default

Wrap the value with [`QuoteValue`](https://carleslc.me/Simple-YAML/doc/Simple-Yaml/org/simpleyaml/configuration/implementation/api/QuoteValue.html) to choose its [quote style](Quote-Styles):

```java
yamlFile.addDefault("message", new QuoteValue<>("Hello", QuoteStyle.DOUBLE));
```

```yaml
message: "Hello"
```

## Defaults that are not written to the file

If you want defaults that work in your code but don't appear in the file, disable `copyDefaults`:

```java
yamlFile.options().copyDefaults(false);

yamlFile.addDefault("port", 8080);
yamlFile.set("host", "localhost");

System.out.println(yamlFile.getInt("port"));
System.out.println(yamlFile.isSet("port"));    // only values of the file
System.out.println(yamlFile.contains("port")); // values of the file and defaults
```

```text
8080
false
true
```

```yaml
host: localhost
```

With `copyDefaults(true)`, which is the default option, `isSet` and `contains` return the same.

## Removing a default

`remove` and `set(path, null)` remove the value of the file, but the default is still there and it will be written again. To remove the default, use `addDefault(path, null)`.

---

Next: [Comments](Comments)
