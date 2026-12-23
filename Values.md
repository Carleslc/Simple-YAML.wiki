## Reading

There is a getter for each common type. All of them receive a [path](Paths-and-Sections), and optionally a value to return if there is nothing at that path.

```yaml
name: Simple
port: 8080
ratio: 0.75
debug: true
```

```java
String name = yamlFile.getString("name");
int port = yamlFile.getInt("port");
double ratio = yamlFile.getDouble("ratio");
boolean debug = yamlFile.getBoolean("debug");

String host = yamlFile.getString("host", "localhost"); // not in the file, returns localhost
int timeout = yamlFile.getInt("timeout", 30);          // not in the file, returns 30
```

| Getter | If the path is missing and has no default |
|---|---|
| `getString` | `null` |
| `getInt`, `getLong`, `getDouble`, `getFloat`, `getShort`, `getByte` | `0` |
| `getBoolean` | `false` |
| `getCharacter` | `'\0'` |
| `getEnum` | `null` |
| `getList` | `null` |
| `getStringList`, `getIntegerList`, `getMapList`... | an empty list |
| `getSection` | `null` |
| `getObject` | `null` |
| `get` | `null` |

`get` returns the object as it is, whatever its type. `getObject` does the same if the object is of the class that you ask for, and it is useful for [your own classes](Object-Serialization). It does not convert the value, so use the other getters for numbers, strings and enums.

A default passed to the getter is only for that call. To write default values to the file, use [`addDefault`](Default-Values).

### Values of the wrong type

Number and boolean getters don't parse strings. If the value has another type, you get the default, the same as if it was missing:

```yaml
port: '8080'
workers: four
```

```java
System.out.println(yamlFile.getInt("port", 80));   // it's a string because of the quotes
System.out.println(yamlFile.getInt("workers", 1)); // it's not a number
System.out.println(yamlFile.getString("port"));
```

```text
80
1
8080
```

`getString` is more flexible, and converts any value to a string.

To tell the user that a value is wrong, instead of using the default silently, check its type first:

```java
if (yamlFile.isSet("workers") && !yamlFile.isInt("workers")) {
    System.out.println("workers must be a number, but it is: " + yamlFile.get("workers"));
}
```

```text
workers must be a number, but it is: four
```

When the values come from a file, whole numbers are `Integer` (or `Long` if they don't fit) and decimals are `Double`. So `isByte`, `isShort`, `isFloat` and `isCharacter` are always `false` after loading, although their getters work. Check them with `isInt`, `isDouble` or `isString`.

## Writing

`set` accepts strings, numbers, booleans, dates, enums, lists, maps and [your own classes](Object-Serialization). It replaces the previous value, and `null` removes it.

```java
yamlFile.set("name", "Simple");
yamlFile.set("port", 8080);
yamlFile.set("version", "1.10");
yamlFile.set("empty", "");
yamlFile.set("text", "First line\nSecond line");
yamlFile.set("note", "Use # for comments");
```

```yaml
name: Simple
port: 8080
version: '1.10'
empty: ''
text: |-
  First line
  Second line
note: 'Use # for comments'
```

Strings only have quotes when they need them. You can change that, see [Quote Styles](Quote-Styles).

## Enums

Since 1.8.8 you can read and write enums directly. The constant is found by its exact name, or by its name in upper case with underscores, so users can write `very-slow` or `very slow` for `VERY_SLOW`.

```java
public enum Mode {
    FAST, SLOW, VERY_SLOW
}
```

```yaml
mode: very-slow
fallback: turbo
```

```java
System.out.println(yamlFile.getEnum("mode", Mode.class));
System.out.println(yamlFile.getEnum("fallback", Mode.class)); // not a valid constant
System.out.println(yamlFile.getEnum("fallback", Mode.class, Mode.FAST));
System.out.println(yamlFile.isEnum("fallback", Mode.class));

yamlFile.set("mode", Mode.SLOW);
```

```text
VERY_SLOW
null
FAST
false
```

```yaml
mode: SLOW
fallback: turbo
```

## Dates

`java.util.Date` is written as a YAML timestamp, in UTC, and it is read back as a `Date`:

```java
yamlFile.set("created", new Date(0));

Date created = yamlFile.getObject("created", Date.class);
```

```yaml
created: 1970-01-01T00:00:00Z
```

The classes of `java.time`, such as `LocalDate` or `Duration`, are not supported directly. Save them as strings, with `toString()` and `parse(...)`, or add a [custom representer](Custom-Types-and-Representers).

## YAML values that may surprise you

These are rules of YAML 1.1, the version of the format that SnakeYAML reads. They only affect values written by hand **without quotes**, because Simple-YAML adds the quotes for you when it saves a string.

```yaml
opening: 12:30
version: 1.10
code: 010
enabled: off
birthday: 2020-07-04
nothing:
```

```java
System.out.println(yamlFile.get("opening"));
System.out.println(yamlFile.get("version"));
System.out.println(yamlFile.get("code"));
System.out.println(yamlFile.get("enabled"));
System.out.println(yamlFile.get("birthday").getClass().getSimpleName());
System.out.println(yamlFile.isSet("nothing"));
```

```text
750
1.1
8
false
Date
false
```

| Written | Read as | Why |
|---|---|---|
| `12:30` | `750` | Numbers with `:` are in base 60. `12:30` is 12 × 60 + 30. |
| `1.10` | `1.1` | It's a decimal number, not a version. |
| `010` | `8` | A leading zero means octal. |
| `on`, `off`, `yes`, `no` | `true` or `false` | They are booleans. |
| `2020-07-04` | a `Date` | It's a timestamp. |
| nothing, `~`, `null` | not set | A null value is the same as a missing key, so the key is not written when you save. |

If you expect one of these as text, tell your users to quote it (`'12:30'`), for example in a [comment](Comments). You can also change these rules with a [custom resolver](Custom-Types-and-Representers#changing-how-plain-values-are-read).

---

Next: [Lists](Lists)
