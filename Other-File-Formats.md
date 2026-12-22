The API of paths, sections, typed getters and default values does not depend on YAML. It's in its own module, `Simple-Configuration`, which has no dependencies.

```xml
<dependency>
    <groupId>com.github.Carleslc.Simple-YAML</groupId>
    <artifactId>Simple-Configuration</artifactId>
    <version>1.8.8</version>
</dependency>
```

If you already use `Simple-Yaml`, these classes are included.

## Configuration in memory

[`MemoryConfiguration`](https://carleslc.me/Simple-YAML/doc/Simple-Configuration/org/simpleyaml/configuration/MemoryConfiguration.html) keeps the values in memory, without any file:

```java
MemoryConfiguration config = new MemoryConfiguration();

config.addDefault("server.port", 8080);
config.set("server.host", "localhost");

System.out.println(config.getString("server.host") + ":" + config.getInt("server.port"));
```

```text
localhost:8080
```

## Supporting another format

Extend [`FileConfiguration`](https://carleslc.me/Simple-YAML/doc/Simple-Configuration/org/simpleyaml/configuration/file/FileConfiguration.html) and implement two methods: `loadFromString` and `saveToString`. The rest, including reading and writing files, is already done.

For example, this class reads and writes `.properties` files:

```java
import org.simpleyaml.configuration.file.FileConfiguration;

import java.io.IOException;
import java.io.StringReader;
import java.util.Properties;

public class PropertiesConfiguration extends FileConfiguration {

    @Override
    public void loadFromString(String contents) throws IOException {
        Properties properties = new Properties();
        properties.load(new StringReader(contents));
        map.clear(); // remove the previous values
        for (String path : properties.stringPropertyNames()) {
            set(path, properties.getProperty(path));
        }
    }

    @Override
    public String saveToString() {
        StringBuilder contents = new StringBuilder();
        for (String path : getKeys(true)) {
            if (!isConfigurationSection(path)) {
                contents.append(path).append('=').append(get(path)).append('\n');
            }
        }
        return contents.toString();
    }
}
```

```java
PropertiesConfiguration config = new PropertiesConfiguration();

config.set("server.host", "localhost");
config.set("server.port", 8080);
config.save("config.properties");

System.out.print(config.saveToString());
```

```text
server.host=localhost
server.port=8080
```

This is a simplified example: it doesn't escape special characters, and all the values are strings when you load them.

If your format supports comments, implement [`Commentable`](https://carleslc.me/Simple-YAML/doc/Simple-Configuration/org/simpleyaml/configuration/comments/Commentable.html) too. It has the methods `setComment` and `getComment`.

To read and write YAML with another library, you don't need this. See [Writing your own implementation](YAML-Implementations#writing-your-own-implementation).

---

Next: [Troubleshooting](Troubleshooting)
