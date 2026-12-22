Simple-YAML keeps the comments of your files, and you can read and write them from code.

There are two types: **block** comments, above a key, and **side** comments, to the right of a value.

```yaml
# Block comment
port: 8080 # Side comment
```

## Keeping the comments of a file

Load the file with comments and they will still be there after saving:

```yaml
# Where the server listens
server:
  host: localhost
  port: 8080 # Needs a restart
```

```java
YamlFile yamlFile = new YamlFile("config.yml");
yamlFile.loadWithComments(); // or createOrLoadWithComments()

yamlFile.set("server.port", 9000);
yamlFile.save();
```

```yaml
# Where the server listens
server:
  host: localhost
  port: 9000 # Needs a restart
```

If you use `load()` or `createOrLoad()` instead, the comments are not read, so **they are lost when you save**. Only the [header](#header-and-footer) is kept.

## Writing comments

`setComment` receives the path of a value or a section. The `#` is added for you.

```java
yamlFile.set("server.host", "localhost");
yamlFile.set("server.port", 8080);

yamlFile.setComment("server", "Where the server listens");
yamlFile.setComment("server.port", "Needs a restart", CommentType.SIDE);
yamlFile.setComment("server.host", "Use 0.0.0.0 to accept\nconnections from any address");
```

```yaml
# Where the server listens
server:
  # Use 0.0.0.0 to accept
  # connections from any address
  host: localhost
  port: 8080 # Needs a restart
```

Things to know:

- Each path has one block comment and one side comment. Setting it again replaces it. Use `\n` for several lines.
- You can set a comment before its value. If the path never gets a value, the comment is not written.
- Set the comments **after** loading the file. Loading replaces all the comments with those of the file.
- `setComment(path, null)` removes the comment.

To set a value and its comments in one go, use the [Path Builder](Path-Builder).

## Reading comments

```yaml
# Where the server listens
server:
  port: 8080 # Needs a restart
```

```java
System.out.println(yamlFile.getComment("server"));
System.out.println(yamlFile.getComment("server.port", CommentType.SIDE));
System.out.println(yamlFile.getComment("server.port")); // no block comment
```

```text
Where the server listens
Needs a restart
null
```

## Comments in lists

Select the element with its [index](Lists#list-indexing), or with its value if it's not repeated:

```java
yamlFile.set("worlds", Arrays.asList("overworld", "nether", "end"));

yamlFile.setComment("worlds[0]", "Always loaded");
yamlFile.setComment("worlds.nether", "Optional", CommentType.SIDE);
yamlFile.setComment("worlds[-1]", "The last one");
```

```yaml
worlds:
  # Always loaded
  - overworld
  - nether # Optional
  # The last one
  - end
```

If the elements are maps, you can also comment their keys, for example `rewards[0].amount`:

```java
yamlFile.setComment("rewards[0]", "First reward");
yamlFile.setComment("rewards[0].amount", "Between 1 and 64");
```

```yaml
rewards:
  # First reward
  - item: diamond
    # Between 1 and 64
    amount: 3
```

## Blank lines

A blank line is a comment too. That is why they are kept when you load a file with comments. To add one above a key:

```java
yamlFile.set("first", 1);
yamlFile.set("second", 2);

yamlFile.setComment("second", "Separated from the first");
yamlFile.setBlankLine("second");
```

```yaml
first: 1

# Separated from the first
second: 2
```

You don't have to do it key by key. The `PRETTY` format adds blank lines between the root keys. See [Comment Formatting](Comment-Formatting).

## Header and footer

The header is the first comment of the file, separated from the first key by a blank line. The footer is the last comment, with no keys below.

```java
yamlFile.setHeader("My application\nhttps://example.com");
yamlFile.setFooter("End of the file");

yamlFile.set("name", "Simple");
yamlFile.setComment("name", "This is the comment of the first key");
```

```yaml
# My application
# https://example.com

# This is the comment of the first key
name: Simple
# End of the file
```

Without the blank line, the first comment belongs to the first key and `getHeader()` returns `null`.

Read them with `getHeader()` and `getFooter()`. You can decorate the header with a border, see [Header format](Comment-Formatting#header-format).

---

Next: [Path Builder](Path-Builder)
