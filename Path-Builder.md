`path` selects a path and lets you chain what you want to do with it. It's the shortest way to write values along with their comments.

```java
yamlFile.path("server.port")
        .set(8080)
        .comment("Where the server listens")
        .commentSide("Needs a restart");
```

```yaml
server:
  # Where the server listens
  port: 8080 # Needs a restart
```

This is the same as:

```java
yamlFile.set("server.port", 8080);
yamlFile.setComment("server.port", "Where the server listens");
yamlFile.setComment("server.port", "Needs a restart", CommentType.SIDE);
```

## Children of a section

Call `path` again to go down to a child, and `parent` to go back up:

```java
yamlFile.path("database")
        .comment("Database connection")
        .path("host")
            .addDefault("localhost")
            .comment("IP or domain")
        .parent()
        .path("port")
            .addDefault(3306);
```

```yaml
# Database connection
database:
  # IP or domain
  host: localhost
  port: 3306
```

For children without comments, `setChild` and `addDefault` with two arguments are shorter:

```java
yamlFile.path("database")
        .comment("Database connection")
        .addDefault("host", "localhost")
        .addDefault("port", 3306)
        .setChild("last-migration", 12);
```

```yaml
# Database connection
database:
  host: localhost
  port: 3306
  last-migration: 12
```

## Splitting a long chain

Keep a section in a variable and use it as many times as you need. It's easier to read when there are many options:

```java
YamlFileWrapper database = yamlFile.path("database").comment("Database connection");

database.path("type")
        .addDefault("h2")
        .comment("h2, mysql or postgres");

database.path("host")
        .addDefault("localhost")
        .comment("Only for mysql and postgres");

database.path("pool.size")
        .addDefault(10);
```

```yaml
# Database connection
database:
  # h2, mysql or postgres
  type: h2
  # Only for mysql and postgres
  host: localhost
  pool:
    size: 10
```

Existing values of the section are kept. You don't have to create the section first.

## Formats

You can choose the [comment format](Comment-Formatting) and the [quote style](Quote-Styles) for each value:

```java
yamlFile.path("name").set("Simple");

yamlFile.path("welcome")
        .set("Hello {player}", QuoteStyle.DOUBLE)
        .comment("Sent when a player joins", YamlCommentFormat.BLANK_LINE);

yamlFile.path("goodbye")
        .set("Bye {player}", QuoteStyle.DOUBLE)
        .comment("Sent when a player leaves")
        .blankLine();
```

```yaml
name: Simple

# Sent when a player joins
welcome: "Hello {player}"

# Sent when a player leaves
goodbye: "Bye {player}"
```

`blankLine()` adds a blank line above, so call it after `comment`.

## Methods

| Method | Does |
|---|---|
| `set(value)`, `set(value, quoteStyle)` | Sets the value of this path |
| `addDefault(value)` | Adds a [default value](Default-Values) for this path |
| `comment(text)`, `comment(text, format)` | Sets the block comment |
| `commentSide(text)`, `commentSide(text, format)` | Sets the side comment |
| `blankLine()` | Adds a blank line above |
| `setChild(child, value)`, `addDefault(child, value)` | The same as `set` and `addDefault`, for a child path |
| `createSection()`, `createSection(child)` | Creates an empty section, removing its previous values |
| `path(child)` | Selects a child path |
| `parent()` | Goes back to the parent, or `null` if there is none |
| `getCurrentPath()` | Returns the full path |

The builder is only for writing. To read values and comments, use the methods of the file, like `yamlFile.getInt("server.port")`.

---

Next: [Recipes](Recipes)
