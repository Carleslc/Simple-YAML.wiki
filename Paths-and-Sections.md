A YAML file is a tree. You reach any value in it with a path: the keys from the root to the value, separated by dots.

```yaml
database:
  type: mysql
  connection:
    host: localhost
    port: 3306
```

```java
String host = yamlFile.getString("database.connection.host"); // localhost
int port = yamlFile.getInt("database.connection.port");       // 3306
```

You don't have to create the intermediate keys. `set` creates them:

```java
yamlFile.set("database.pool.size", 10);
```

```yaml
database:
  pool:
    size: 10
```

## Sections

A key that has other keys inside is a [`ConfigurationSection`](https://carleslc.me/Simple-YAML/doc/Simple-Configuration/org/simpleyaml/configuration/ConfigurationSection.html). It has the same methods as the file to read and set values, with paths relative to the section.

```yaml
database:
  type: mysql
  connection:
    host: localhost
    port: 3306
```

```java
ConfigurationSection connection = yamlFile.getSection("database.connection");

String host = connection.getString("host");
connection.set("port", 3307); // same as yamlFile.set("database.connection.port", 3307)

connection.getName();        // connection
connection.getCurrentPath(); // database.connection
connection.getParent();      // the database section
```

`getSection` is a shorter name for `getConfigurationSection`, available since 1.8.6. Both return `null` if there is no section at that path. The file itself is the root section, and its name is empty.

You often don't need the section at all. Use it when you pass a part of the configuration to another class, or when you go through keys that you don't know in advance.

### Creating sections

`createSection` creates an **empty** section. If the path already had values, they are gone. To keep them, check first:

```java
ConfigurationSection database = yamlFile.getSection("database");

if (database == null) {
    database = yamlFile.createSection("database");
}
```

If you only want to write values without repeating the first part of the path, use the [Path Builder](Path-Builder). It adds values to the section without replacing it.

## Going through the keys

`getKeys(false)` returns the direct keys of a section. With `true` it also returns the nested ones, as paths.

```yaml
users:
  anna:
    level: 3
  marc:
    level: 7
```

```java
ConfigurationSection users = yamlFile.getSection("users");

for (String name : users.getKeys(false)) {
    System.out.println(name + " has level " + users.getInt(name + ".level"));
}

System.out.println(users.getKeys(true));
```

```text
anna has level 3
marc has level 7
[anna, anna.level, marc, marc.level]
```

`getValues` works the same way and returns a map with the values. Nested sections appear in it as `ConfigurationSection` objects. If you prefer plain maps, use `getMapValues`.

```java
yamlFile.getSection("users.anna").getValues(false).forEach((key, value) -> {
    System.out.println(key + " = " + value);
});
```

```text
level = 3
```

## Checking what is there

| Method | Returns `true` if |
|---|---|
| `isSet("a.b")` | there is a value or a section at the path |
| `isSection("a.b")` | it is a section |
| `isString("a.b")`, `isInt("a.b")`, `isList("a.b")`... | it is a value of that type |

`isSection` is a shorter name for `isConfigurationSection`, available since 1.8.9.

Default values also count, unless you disable [`copyDefaults`](Default-Values#defaults-that-are-not-written-to-the-file).

## Removing values and sections

```yaml
users:
  anna:
    level: 3
  marc:
    level: 7
```

```java
yamlFile.remove("users.anna"); // same as yamlFile.set("users.anna", null)
```

```yaml
users:
  marc:
    level: 7
```

## Keys with dots

If your keys have dots, like domains or file names, change the path separator **before loading the file**:

```yaml
hosts:
  play.example.com:
    port: 25565
```

```java
YamlFile yamlFile = new YamlFile("hosts.yml");
yamlFile.options().pathSeparator('/');
yamlFile.load();

int port = yamlFile.getInt("hosts/play.example.com/port"); // 25565
```

With the default separator, `play.example.com` is read as three nested sections (`play`, `example` and `com`), and that is how it would be saved again.

You can write `\.` in a path so that a dot does not split it, but the backslash becomes part of the key: `set("a\\.b", 1)` writes the key `a\.b`. For keys with real dots, change the separator.

## Numeric keys

Keys are always strings. If a key looks like a number it is written with quotes, so it is still a string when the file is read again:

```java
yamlFile.set("users.192230467519512576.xp", 100);
```

```yaml
users:
  '192230467519512576':
    xp: 100
```

Without the quotes the file can be read too. If you want to write them that way, see [Custom Types and Representers](Custom-Types-and-Representers#numeric-keys-without-quotes).

---

Next: [Values](Values)
