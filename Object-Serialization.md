You can save objects of your own classes and get them back as objects, instead of reading each field by hand.

## Making a class serializable

Implement [`ConfigurationSerializable`](https://carleslc.me/Simple-YAML/doc/Simple-Configuration/org/simpleyaml/configuration/serialization/ConfigurationSerializable.html). It needs a method to convert the object to a map, and another one to create the object from that map:

```java
import org.simpleyaml.configuration.serialization.ConfigurationSerializable;
import org.simpleyaml.configuration.serialization.SerializableAs;

import java.util.LinkedHashMap;
import java.util.Map;

@SerializableAs("Player")
public class Player implements ConfigurationSerializable {

    private final String name;
    private final int level;

    public Player(String name, int level) {
        this.name = name;
        this.level = level;
    }

    @Override
    public Map<String, Object> serialize() {
        Map<String, Object> map = new LinkedHashMap<>(); // keeps the order of the fields
        map.put("name", name);
        map.put("level", level);
        return map;
    }

    public static Player deserialize(Map<String, Object> map) {
        return new Player((String) map.get("name"), (int) map.get("level"));
    }

    @Override
    public String toString() {
        return name + " (level " + level + ")";
    }
}
```

Register the class once, before loading any file that has objects of it. For example, when your program starts:

```java
ConfigurationSerialization.registerClass(Player.class);
```

Now you can use it like any other value:

```java
yamlFile.set("owner", new Player("Anna", 12));

Player owner = yamlFile.getObject("owner", Player.class);
```

```yaml
owner:
  ==: Player
  name: Anna
  level: 12
```

The `==` key says which class the object belongs to. It's the name in `@SerializableAs`, or the full name of the class if you don't use that annotation. We recommend using it: if you rename the class or move it to another package, your files will still work.

## Reading objects

[`getObject`](https://carleslc.me/Simple-YAML/doc/Simple-Configuration/org/simpleyaml/configuration/ConfigurationSection.html#getObject(java.lang.String,java.lang.Class)) returns `null` if the path is missing or the value is not of that class. You can also give a default for that call, or set one with [`addDefault`](Default-Values):

```java
Player owner = yamlFile.getObject("owner", Player.class);
Player guest = yamlFile.getObject("guest", Player.class, new Player("Guest", 1));
```

[`getObject`](https://carleslc.me/Simple-YAML/doc/Simple-Configuration/org/simpleyaml/configuration/ConfigurationSection.html#getObject(java.lang.String,java.lang.Class)) is available since 1.8.9. Before that version, use a cast: `(Player) yamlFile.get("owner")`, which throws a `ClassCastException` if the user has written something else.

## Lists of objects

```yaml
players:
  - ==: Player
    name: Anna
    level: 12
  - ==: Player
    name: Marc
    level: 7
```

```java
for (Object player : yamlFile.getList("players")) {
    System.out.println((Player) player);
}

// You can also get one of them, or read a field directly
System.out.println(yamlFile.getObject("players[0]", Player.class));
System.out.println(yamlFile.getString("players[-1].name"));
```

```text
Anna (level 12)
Marc (level 7)
Anna (level 12)
Marc
```

The fields can be read by path, but not changed. To change an object, get it, modify it and `set` it again.

## Objects inside objects

A field can be another serializable object, a list or a map. Register all the classes involved.

```java
import org.simpleyaml.configuration.serialization.ConfigurationSerializable;
import org.simpleyaml.configuration.serialization.SerializableAs;

import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

@SerializableAs("Team")
public class Team implements ConfigurationSerializable {

    private final Player captain;
    private final List<String> colors;

    public Team(Player captain, List<String> colors) {
        this.captain = captain;
        this.colors = colors;
    }

    @SuppressWarnings("unchecked")
    public Team(Map<String, Object> map) { // a constructor, instead of the deserialize method
        this((Player) map.get("captain"), (List<String>) map.get("colors"));
    }

    @Override
    public Map<String, Object> serialize() {
        Map<String, Object> map = new LinkedHashMap<>();
        map.put("captain", captain);
        map.put("colors", colors);
        return map;
    }
}
```

```java
ConfigurationSerialization.registerClass(Team.class);

yamlFile.set("team", new Team(new Player("Anna", 12), Arrays.asList("red", "white")));
```

```yaml
team:
  ==: Team
  captain:
    ==: Player
    name: Anna
    level: 12
  colors:
    - red
    - white
```

As in `Team`, you can use a public constructor that receives the map instead of the static method `deserialize`. A static method called `valueOf` is also valid.

## Things to know

- **Numbers.** Whole numbers are read as `Integer`, or `Long` if they are too big, and decimals as `Double`. For a `long`, `float` or `short` field, use `((Number) map.get("field")).longValue()`.
- **Missing fields.** If a user removes a field, `map.get` returns `null`. Use `map.getOrDefault("level", 1)` to avoid errors.
- **Errors.** If `deserialize` throws an exception, it's logged and the value is not set, so it will not be in the file the next time you save. Check the types of the fields if users can edit them.
- **Classes that are not registered.** Loading the file fails with `Could not deserialize object`. Only registered classes can be created from a file, so a user can't use it to create arbitrary objects.

## Without the `==` key

If users edit the file by hand, you may prefer not to show the `==` key. In that case, convert the section yourself:

```yaml
owner:
  name: Anna
  level: 12
```

```java
ConfigurationSection section = yamlFile.getSection("owner");
Player owner = Player.deserialize(section.getValues(false));

System.out.println(owner);
```

```text
Anna (level 12)
```

To save it, set the map: `yamlFile.set("owner", owner.serialize())`.

For classes that you can't modify, such as `UUID` or `Duration`, use a [custom representer](Custom-Types-and-Representers).

---

Next: [YAML Implementations](YAML-Implementations)
