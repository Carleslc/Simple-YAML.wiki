Solutions to common needs, ready to adapt to your project.

- [A configuration class](#a-configuration-class)
- [A default file with comments](#a-default-file-with-comments)
- [Reloading](#reloading)
- [Renaming options in a new version](#renaming-options-in-a-new-version)
- [Options that can be disabled](#options-that-can-be-disabled)
- [Storing records](#storing-records)
- [Threads and many files](#threads-and-many-files)

## A configuration class

Keep the paths, the defaults and the comments in one class. The rest of your program uses normal methods and doesn't know about YAML.

```java
import org.simpleyaml.configuration.comments.format.YamlCommentFormat;
import org.simpleyaml.configuration.file.YamlFile;

import java.io.IOException;

public class AppConfig {

    private final YamlFile yamlFile;

    public AppConfig(String file) throws IOException {
        yamlFile = new YamlFile(file);
        yamlFile.createOrLoadWithComments();

        yamlFile.setCommentFormat(YamlCommentFormat.PRETTY);

        yamlFile.path("language")
                .addDefault("en")
                .comment("Language of the messages: en, es, fr");

        yamlFile.path("server")
                .comment("Connection settings")
                .addDefault("host", "localhost")
                .addDefault("port", 8080);

        yamlFile.save(); // writes the options that were missing
    }

    public String getLanguage() {
        return yamlFile.getString("language");
    }

    public String getHost() {
        return yamlFile.getString("server.host");
    }

    public int getPort() {
        return yamlFile.getInt("server.port");
    }
}
```

```java
AppConfig config = new AppConfig("config.yml");
int port = config.getPort();
```

```yaml
# Language of the messages: en, es, fr
language: en

# Connection settings
server:
  host: localhost
  port: 8080
```

## A default file with comments

Write the default configuration as a YAML file in the resources of your project, with all the comments you want. The first time, it is copied to disk. After that, only the options that the user is missing are added, with their comments.

```java
import org.simpleyaml.configuration.comments.CommentType;
import org.simpleyaml.configuration.comments.format.YamlCommentFormat;
import org.simpleyaml.configuration.file.YamlFile;

import java.io.IOException;
import java.util.Set;

public class DefaultFile {

    public static YamlFile load(String file, String resource) throws IOException {
        YamlFile defaults = YamlFile.loadConfiguration(() -> DefaultFile.class.getResourceAsStream(resource), true);
        YamlFile yamlFile = new YamlFile(file);

        if (!yamlFile.exists()) {
            defaults.save(file);
        }

        yamlFile.loadWithComments();

        Set<String> userPaths = yamlFile.getKeys(true); // before setting the defaults

        yamlFile.setDefaults(defaults);

        for (String path : defaults.getKeys(true)) {
            if (!userPaths.contains(path)) {
                copyComment(defaults, yamlFile, path, CommentType.BLOCK);
                copyComment(defaults, yamlFile, path, CommentType.SIDE);
            }
        }

        yamlFile.save();

        return yamlFile;
    }

    private static void copyComment(YamlFile from, YamlFile to, String path, CommentType type) {
        String comment = from.getComment(path, type, YamlCommentFormat.RAW); // RAW keeps the blank lines
        if (comment != null) {
            to.setComment(path, comment, type, YamlCommentFormat.RAW);
        }
    }
}
```

For example, with this file of the user and this `defaults.yml` of a new version:

```yaml
# Do not touch, ask Anna first
server:
  port: 9000
```

```yaml
# Connection settings
server:
  # IP or domain
  host: localhost
  port: 8080

# Send usage statistics
metrics: true # New in version 2
```

```java
YamlFile yamlFile = DefaultFile.load("config.yml", "/defaults.yml");
```

_config.yml_

```yaml
# Do not touch, ask Anna first
server:
  # IP or domain
  host: localhost
  port: 9000

# Send usage statistics
metrics: true # New in version 2
```

If the default file has a header, it replaces the header of the user. To write no header at all, use `yamlFile.options().copyHeader(false)`.

## Reloading

Call `loadWithComments()` again to read the changes made to the file:

```java
yamlFile.loadWithComments();
```

All the values are replaced by the ones of the file, and the default values are kept. If the file cannot be loaded, an exception is thrown and the previous values are still there. Before version 1.8.8, the keys that were only in memory were not removed.

If other threads may be reading the configuration at that moment, load the file in a new object and replace the old one only if everything went well:

```java
import org.simpleyaml.configuration.file.YamlFile;

import java.io.IOException;

public class ReloadableConfig {

    private volatile YamlFile yamlFile;

    public ReloadableConfig(String file) throws IOException {
        yamlFile = load(file);
    }

    public boolean reload() {
        try {
            yamlFile = load(yamlFile.getFilePath());
            return true;
        } catch (IOException e) { // also InvalidConfigurationException
            System.err.println("The configuration was not reloaded: " + e.getMessage());
            return false;
        }
    }

    public YamlFile get() {
        return yamlFile;
    }

    private static YamlFile load(String file) throws IOException {
        YamlFile yamlFile = new YamlFile(file);
        yamlFile.createOrLoadWithComments();
        // Add your defaults here
        return yamlFile;
    }
}
```

Other classes should ask for the configuration each time with `get()`, instead of storing the `YamlFile`. Otherwise they would keep the old one.

## Renaming options in a new version

Store a version number in the file and move the values before adding the defaults:

```yaml
# Where to listen
host: 192.168.1.10
```

```java
private static void move(YamlFile yamlFile, String from, String to) {
    if (yamlFile.isSet(from)) {
        yamlFile.set(to, yamlFile.get(from));
        yamlFile.setComment(to, yamlFile.getComment(from));
        yamlFile.remove(from);
    }
}
```

```java
int version = yamlFile.getInt("config-version", 1);

if (version < 2) {
    move(yamlFile, "host", "server.host");
}

yamlFile.set("config-version", 2);
yamlFile.addDefault("server.host", "localhost");
```

```yaml
server:
  # Where to listen
  host: 192.168.1.10
config-version: 2
```

This moves values and lists. To move a whole section, move each of its values.

## Options that can be disabled

Don't comment lines out to disable them. A commented line is no longer data, so its value is lost. Use a boolean, or an `enabled` option if the feature has more settings:

```java
yamlFile.path("update-check")
        .comment("Check for new versions")
        .addDefault("enabled", true)
        .addDefault("interval-hours", 24);
```

```yaml
# Check for new versions
update-check:
  enabled: true
  interval-hours: 24
```

## Storing records

You can use a section as a map of records, with the identifier of each one as the key:

```java
String id = "192230467519512576";

int xp = yamlFile.getInt("users." + id + ".xp"); // 0 if it's a new user
yamlFile.set("users." + id + ".xp", xp + 100);

ConfigurationSection users = yamlFile.getSection("users");

for (String userId : users.getKeys(false)) {
    System.out.println(userId + ": " + users.getInt(userId + ".xp") + " XP");
}
```

```text
192230467519512576: 100 XP
```

```yaml
users:
  '192230467519512576':
    xp: 100
```

If a record has several fields, [save your own class](Object-Serialization). If the identifiers may contain dots, [change the path separator](Paths-and-Sections#keys-with-dots).

The whole file is written each time you save. YAML works well for configuration and small amounts of data. For large or frequently updated data, use a database.

## Threads and many files

`YamlFile` is not synchronized. If several threads use the same file, protect it with a lock, or do all the changes from one thread.

Different `YamlFile` objects can be used from different threads. Before version 1.8.8 there was an exception: `YamlCommentFormat.PRETTY` and `BLANK_LINE` were not thread-safe. If you can't update, use `new PrettyYamlCommentFormatter()` or `new BlankLineYamlCommentFormatter()` for each file.

If you work with many files, such as one for each user:

- Don't share the same `YamlImplementation` between several files. It stores the options and the comments of the last one, so they would be mixed.
- Each `YamlFile` has its own YAML parser and its own comments, so keep loaded only the ones you are using.
- Use `load()` instead of `loadWithComments()` if they don't have comments.

---

Next: [Comment Formatting](Comment-Formatting)
