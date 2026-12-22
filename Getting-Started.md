[`YamlFile`](https://carleslc.me/Simple-YAML/doc/Simple-Yaml/org/simpleyaml/configuration/file/YamlFile.html) is the class you will use for almost everything. It represents a YAML file: you load it, read or change its values in memory, and save it.

## Your first file

```java
import org.simpleyaml.configuration.file.YamlFile;

import java.io.IOException;

public class GettingStarted {

    public static void main(String[] args) throws IOException {
        YamlFile yamlFile = new YamlFile("config.yml");

        // Create the file if it does not exist, and load it
        yamlFile.createOrLoadWithComments();

        // Default values are only used if the file does not have them yet
        yamlFile.addDefault("name", "My application");
        yamlFile.addDefault("server.host", "localhost");
        yamlFile.addDefault("server.port", 8080);

        // set always overwrites the value
        yamlFile.set("last-start", "2026-01-15");

        yamlFile.setComment("server", "Restart after changing these values");

        // Write the changes to disk
        yamlFile.save();

        // Read values
        System.out.println(yamlFile.getString("name") + " on port " + yamlFile.getInt("server.port"));
    }
}
```

```text
My application on port 8080
```

_config.yml_

```yaml
name: My application
# Restart after changing these values
server:
  host: localhost
  port: 8080
last-start: '2026-01-15'
```

Edit `server.port` by hand and run it again. Your value is kept, because `addDefault` does not replace existing values. See [Default Values](Default-Values).

The missing folders of the path are created along with the file, so `new YamlFile("settings/config.yml")` also works.

## Loading

| Method | If the file does not exist | Comments |
|---|---|---|
| `createOrLoadWithComments()` | Creates it empty | Kept |
| `createOrLoad()` | Creates it empty | Lost when saving |
| `loadWithComments()` | Throws an exception | Kept |
| `load()` | Throws an exception | Lost when saving |

Use the methods with comments if the file has any, or if a user may write them. The other ones are faster and enough for files that only your program reads and writes.

An invalid YAML file throws [`InvalidConfigurationException`](https://carleslc.me/Simple-YAML/doc/Simple-Configuration/org/simpleyaml/exceptions/InvalidConfigurationException.html), which is an `IOException`. Its message has the line and column of the problem, so it's worth showing it to the user:

```yaml
server:
  port: [8080
name: My application
```

```java
try {
    yamlFile.loadWithComments();
} catch (InvalidConfigurationException e) {
    System.err.println("config.yml is not valid: " + e.getMessage());
} catch (IOException e) {
    System.err.println("config.yml cannot be read: " + e.getMessage());
}
```

## Saving

Everything happens in memory until you call `save()`. If a change does not appear in the file, check that you save the same `YamlFile` object that you changed.

```java
yamlFile.save();                      // to its own file
yamlFile.save("backup/config.yml");   // to another file
String yaml = yamlFile.saveToString(); // to a String
```

To read the file again, use a new `YamlFile`. Calling `load()` twice on the same object updates the values that are in the file, but it does not remove the keys that you only have in memory. See [Reloading](Recipes#reloading).

## Working with the file

```java
yamlFile.exists();                         // true if the file is on disk
yamlFile.getFilePath();                    // absolute path
yamlFile.getConfigurationFile().getName(); // config.yml
yamlFile.getSize();                        // size in bytes
yamlFile.copyTo("copy.yml");
yamlFile.deleteFile();
```

`yamlFile.getName()` is not the name of the file. It is the name of the section, which is empty for the root. See [Paths and Sections](Paths-and-Sections).

## Without a file

A `YamlFile` does not need a file. You can build one in memory, or load it from other sources:

```yaml
name: From a resource
```

```java
YamlFile memory = new YamlFile();
memory.set("name", "In memory");

// From a String
YamlFile parsed = YamlFile.loadConfigurationFromString("name: From a string");

// From a resource inside your jar
YamlFile resource = YamlFile.loadConfiguration(() -> MyApp.class.getResourceAsStream("/defaults.yml"));

// From any Reader
YamlFile read = YamlFile.loadConfiguration(() -> new StringReader("name: From a reader"));
```

Pass `true` as the second argument to keep the comments, for example `YamlFile.loadConfigurationFromString(yaml, true)`. The stream and the reader go inside a lambda because the source is opened more than once.

If you want to save one of these to disk, give it a file first with `setConfigurationFile("config.yml")`, or use `save("config.yml")`.

---

Next: [Paths and Sections](Paths-and-Sections)
