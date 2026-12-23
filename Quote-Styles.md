Strings can be written in several ways in YAML. The value you read is the same with all of them.

```java
yamlFile.set("plain", "Hello", QuoteStyle.PLAIN);
yamlFile.set("single", "Hello", QuoteStyle.SINGLE);
yamlFile.set("double", "Hello", QuoteStyle.DOUBLE);
yamlFile.set("literal", "Hello\nWorld", QuoteStyle.LITERAL);
yamlFile.set("folded", "Hello\nWorld", QuoteStyle.FOLDED);
```

```yaml
plain: Hello
single: 'Hello'
double: "Hello"
literal: |-
  Hello
  World
folded: >-
  Hello

  World
```

`PLAIN` is the default. It writes the string without quotes if possible, and uses single quotes if they are needed:

```java
yamlFile.set("text", "This is plain");
yamlFile.set("hash", "# this is a value, not a comment");
yamlFile.set("number", "123");
yamlFile.set("quotes", "\"Hello\"");
```

```yaml
text: This is plain
hash: '# this is a value, not a comment'
number: '123'
quotes: '"Hello"'
```

The getters return the value without its style. The exceptions are `getValues`, and `getList` if you gave a style to one of its elements by index: they return the `QuoteValue` objects, which have both the value and the style.

You don't need to choose a style to get a valid file. It's a matter of presentation, or of helping your users: if the example is already quoted, they will be less likely to write a special character without quotes.

## For a type of value

Set the style once for all the strings:

```java
yamlFile.options().quoteStyleDefaults()
        .setQuoteStyle(String.class, QuoteStyle.DOUBLE)
        .setQuoteStyle(List.class, QuoteStyle.DOUBLE);

yamlFile.set("language", "en");
yamlFile.set("worlds", Arrays.asList("overworld", "nether"));
yamlFile.set("port", 8080);
yamlFile.set("name", "Simple", QuoteStyle.PLAIN); // you can still change it for one value
```

```yaml
language: "en"
worlds:
  - "overworld"
  - "nether"
port: 8080
name: Simple
```

It applies to the values that you `set` after this call. The elements of a list take the style of `List.class`, not the style of `String.class`. If the list may have numbers or booleans, keep it `PLAIN`, for the reason in the next section.

There is also `setDefaultQuoteStyle`, which changes the style of everything, including keys and numbers. The result is not easy to read, because values that are not strings need a type mark to keep their type:

```java
yamlFile.options().quoteStyleDefaults().setDefaultQuoteStyle(QuoteStyle.DOUBLE);

yamlFile.set("language", "en");
yamlFile.set("port", 8080);
```

```yaml
"language": "en"
"port": !!int "8080"
```

## For default values

The styles by type don't apply to `addDefault`. Use a `QuoteValue`, or set the defaults with a `YamlConfiguration`:

```java
yamlFile.addDefault("message", new QuoteValue<>("Hello", QuoteStyle.DOUBLE));
```

```yaml
message: "Hello"
```

```java
YamlConfiguration defaults = new YamlConfiguration();
defaults.options().quoteStyleDefaults().setQuoteStyle(String.class, QuoteStyle.DOUBLE);
defaults.set("message", "Hello");
defaults.set("language", "en");

yamlFile.setDefaults(defaults);
```

```yaml
message: "Hello"
language: "en"
```

## For the values of a loaded file

The quotes of a file are not remembered. When you load it and save it again, each value is written with the default style:

```yaml
message: "Hello"
language: "en"
```

```java
yamlFile.save();
```

```yaml
message: Hello
language: en
```

If you want to keep them, set the values again with their style before saving:

```java
private static void quote(YamlFile yamlFile, QuoteStyle style, String... paths) {
    for (String path : paths) {
        if (yamlFile.isSet(path)) {
            yamlFile.set(path, yamlFile.get(path), style);
        }
    }
}
```

```java
quote(yamlFile, QuoteStyle.DOUBLE, "message", "language");
yamlFile.save();
```

```yaml
message: "Hello"
language: "en"
```

## Keys without a value

`set(path, null)` removes the key. If you give it a quote style, the key is written with no value:

```java
yamlFile.set("nickname", null, QuoteStyle.PLAIN);
```

```yaml
nickname:
```

When the file is read again, a key without a value is the same as a missing one.

---

Next: [Options](Options)
