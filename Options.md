Each file has its own options, in `yamlFile.options()`. Set them before loading or changing the file.

| Option | Default | Does |
|---|---|---|
| `indent(int)` | `2` | Spaces of each level, from 2 to 9 |
| `indentList(int)` | `2` | Extra spaces of the list elements, from 0 to `indent` |
| `pathSeparator(char)` | `.` | Separates the keys of a [path](Paths-and-Sections#keys-with-dots). It does not change the file. |
| `charset(Charset)` | UTF-8 | Encoding to read and write the file |
| `copyDefaults(boolean)` | `true` | Writes the [default values](Default-Values) to the file |
| `header(String)` | `null` | The same as `setHeader` |
| `copyHeader(boolean)` | `true` | Writes the header. If the defaults have a header, that one is used. |
| `headerFormatter(...)` | `# ` | [Header format](Comment-Formatting#header-format) |
| `commentFormatter(...)` | `DEFAULT` | [Comment format](Comment-Formatting). The same as `setCommentFormat`. |
| `quoteStyleDefaults()` | `PLAIN` | [Quote styles](Quote-Styles) by type |
| `useComments(boolean)` | `false` | Reads and writes comments. It's enabled by `loadWithComments` and `setComment`. |

## Indentation

```java
yamlFile.options().indent(4).indentList(0);

yamlFile.set("server.worlds", Arrays.asList("overworld", "nether"));
```

```yaml
server:
    worlds:
    - overworld
    - nether
```

Both forms of lists, with and without extra indentation, are valid YAML.

## Encoding

Files are read and written in UTF-8, whatever the encoding of the system is. To use another one:

```java
yamlFile.options().charset(StandardCharsets.UTF_16);
```

With an encoding that is not Unicode, such as ISO-8859-1, special characters are written as escape sequences (`"\xf1"`). They are read back correctly, but they are harder to edit by hand.

If you see strange characters with UTF-8, check that your text editor also opens the file as UTF-8, and that your source code is compiled with that encoding.

## Long lines

Strings longer than 80 characters are split into several lines. This only changes how the file looks: the value is the same, without line breaks.

The width is an option of SnakeYAML, so you have to get it from the [implementation](YAML-Implementations):

```java
import org.simpleyaml.configuration.implementation.SimpleYamlImplementation;
import org.simpleyaml.configuration.implementation.snakeyaml.lib.DumperOptions;

DumperOptions dumperOptions = ((SimpleYamlImplementation) yamlFile.getImplementation()).getDumperOptions();

dumperOptions.setWidth(120);         // split at 120 characters
dumperOptions.setSplitLines(false);  // or don't split at all
```

For example:

```java
// With setWidth(40)
yamlFile.set("text", "This is a long text that does not fit in a single line of the file");
```

```yaml
text: This is a long text that does not fit
  in a single line of the file
```

Another way is to use `QuoteStyle.LITERAL`, which only breaks the line where the string has a `\n`. It's a good choice for long texts with paragraphs:

```java
yamlFile.set("text", "This is a long text that does not fit in 40 characters\nand this is another line", QuoteStyle.LITERAL);
```

```yaml
text: |-
  This is a long text that does not fit in 40 characters
  and this is another line
```

## Limits and duplicate keys

SnakeYAML has some limits to protect your program from malicious files. The one you may find is the size: files with more than 3 million characters are rejected. You can raise it for files that you trust:

```java
LoaderOptions loaderOptions = ((SimpleYamlImplementation) yamlFile.getImplementation()).getLoaderOptions();
loaderOptions.setCodePointLimit(10 * 1024 * 1024);
```

If a key is repeated in the same section, the last value is used. To reject the file instead, create the implementation with that option:

```java
LoaderOptions loaderOptions = new LoaderOptions();
loaderOptions.setAllowDuplicateKeys(false);

YamlFile yamlFile = new YamlFile(new SimpleYamlImplementation(loaderOptions, new DumperOptions()));
yamlFile.setConfigurationFile("config.yml");
```

`DumperOptions` and `LoaderOptions` are in the package `org.simpleyaml.configuration.implementation.snakeyaml.lib`.

## The same options for several files

If you repeat the same options in all your files, put them in your own implementation. See [A reusable configuration](YAML-Implementations#a-reusable-configuration).

---

Next: [Object Serialization](Object-Serialization)
