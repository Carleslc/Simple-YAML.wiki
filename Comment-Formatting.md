The comment format decides what is written around the text of your comments: the prefix, blank lines, borders... It applies to the comments you add from code. The comments of a file that you load are kept as they are.

## Built-in formats

Choose one with `setCommentFormat`, before setting the comments:

```java
yamlFile.setCommentFormat(YamlCommentFormat.PRETTY);

yamlFile.path("name").set("Simple").comment("Name of the application");

yamlFile.path("server").comment("Connection settings")
        .path("port").set(8080).comment("Port to listen").commentSide("Needs a restart");
```

```yaml
# Name of the application
name: Simple

# Connection settings
server:
  # Port to listen
  port: 8080 # Needs a restart
```

| Format | Block comments | Side comments |
|---|---|---|
| `DEFAULT` | `# comment` | ` # comment` |
| `PRETTY` | Same, with a blank line above the root keys, except the first one | Same as `DEFAULT` |
| `BLANK_LINE` | Same, always with a blank line above | On the line below the value |
| `RAW` | Same as `DEFAULT` | Same as `DEFAULT` |

`RAW` is different when **reading**: `getComment` returns the comment exactly as it is in the file, with the `#` and the blank lines. The others return only the text.

```yaml
name: Simple

# Port to listen
port: 8080
```

```java
System.out.println("[" + yamlFile.getComment("port") + "]");
System.out.println("[" + yamlFile.getComment("port", YamlCommentFormat.RAW) + "]");
```

```text
[Port to listen]
[
# Port to listen]
```

## Format of a single comment

Pass the format as the last argument to use it only once:

```java
yamlFile.path("a").set(1);
yamlFile.path("b").set(2).comment("With a blank line", YamlCommentFormat.BLANK_LINE);
yamlFile.path("c").set(3).comment("Without it");
```

```yaml
a: 1

# With a blank line
b: 2
# Without it
c: 3
```

If every line of a comment is blank or already starts with `#`, no prefix is added. You can use this to write a comment exactly as you want:

```java
yamlFile.path("name").set("Simple").comment("#=====\n#  Hi\n#=====");
```

```yaml
#=====
#  Hi
#=====
name: Simple
```

## Custom prefixes and borders

Create a formatter and change its prefixes and suffixes:

```java
YamlCommentFormatter formatter = new PrettyYamlCommentFormatter();

formatter.blockFormatter()
        .prefix("#------------------------------#\n# ", "# ") // first line, other lines
        .suffix("\n#------------------------------#");        // last line

formatter.sideFormatter().prefix("  # ");

yamlFile.setCommentFormat(formatter);

yamlFile.path("name").set("Simple").comment("Name of the application").commentSide("Visible to users");
yamlFile.path("port").set(8080).comment("Port to listen\nNeeds a restart");
```

```yaml
#------------------------------#
# Name of the application
#------------------------------#
name: Simple  # Visible to users

#------------------------------#
# Port to listen
# Needs a restart
#------------------------------#
port: 8080
```

Start from `new YamlCommentFormatter()` if you don't want the blank lines of `PRETTY`.

Every line of a prefix or a suffix has to be blank or start with `#`, and the prefix of side comments has to start with a space. Otherwise the YAML would not be valid, and an `IllegalArgumentException` is thrown.

If you read one of these comments with `getComment`, the lines of the border are part of the text.

### Change the format in use

`yamlFile.options().commentFormatter()` returns the formatter of the file. You can also change it directly, before setting the comments. It does not affect other files:

```java
yamlFile.options().commentFormatter().blockFormatter().prefix("## ");

yamlFile.set("port", 8080);
yamlFile.setComment("port", "Port to listen");
```

```yaml
## Port to listen
port: 8080
```

To use it in all the files that you create later, change the shared format instead:

```java
YamlCommentFormat.DEFAULT.commentFormatter().blockFormatter().prefix("## ");
```

`YamlCommentFormat.reset()` restores the original formats.

Before version 1.8.8, `options().commentFormatter()` returned the shared format, so a change in one file affected all of them.

## Custom formatters

For anything else, extend a formatter and override `dump`, which receives the text and returns what is written to the file. This one splits long comments into several lines:

```java
import org.simpleyaml.configuration.comments.CommentType;
import org.simpleyaml.configuration.comments.KeyTree;
import org.simpleyaml.configuration.comments.format.PrettyYamlCommentFormatter;

public class WrapCommentFormatter extends PrettyYamlCommentFormatter {

    private final int width;

    public WrapCommentFormatter(int width) {
        this.width = width;
    }

    @Override
    public String dump(String comment, CommentType type, KeyTree.Node node) {
        if (comment != null && type == CommentType.BLOCK) {
            comment = wrap(comment, width - node.getIndentation() - 2);
        }
        return super.dump(comment, type, node);
    }

    private static String wrap(String text, int width) {
        StringBuilder result = new StringBuilder();
        int length = 0;
        for (String word : text.split(" ")) {
            if (length > 0 && length + 1 + word.length() > width) {
                result.append('\n');
                length = 0;
            } else if (length > 0) {
                result.append(' ');
                length++;
            }
            result.append(word);
            length += word.length();
        }
        return result.toString();
    }
}
```

```java
yamlFile.setCommentFormat(new WrapCommentFormatter(40));

yamlFile.path("cache.size").set(500)
        .comment("Maximum number of elements that are kept in memory before removing the oldest ones");
```

```yaml
cache:
  # Maximum number of elements that are
  # kept in memory before removing the
  # oldest ones
  size: 500
```

The node gives you information about the key, like `node.getIndentation()` or `node.getName()`. To also change how comments are read, override `parse`.

## Header format

The header has its own format, in `options().headerFormatter()`.

```java
yamlFile.options().headerFormatter()
        .prefixFirst("######################")
        .commentPrefix("##  ")
        .commentSuffix("  ##")
        .suffixLast("######################");

yamlFile.setHeader("HEADER COMMENT");
yamlFile.set("name", "Simple");
```

```yaml
######################
##  HEADER COMMENT  ##
######################

name: Simple
```

| Method | Adds |
|---|---|
| `prefixFirst` | A line above the header |
| `commentPrefix` | Text before each line. It's `# ` by default. |
| `commentSuffix` | Text after each line. Lines are not aligned, so give them the same length if you want a closed border. |
| `suffixLast` | A line below the header |

`getHeader()` returns the header with its format, and `options().header()` returns the text that you set.

---

Next: [Quote Styles](Quote-Styles)
