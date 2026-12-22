## Reading and writing

```java
yamlFile.set("worlds", Arrays.asList("overworld", "nether", "end"));
yamlFile.set("levels", Arrays.asList(1, 5, 10));

List<String> worlds = yamlFile.getStringList("worlds");
List<Integer> levels = yamlFile.getIntegerList("levels");
```

```yaml
worlds:
  - overworld
  - nether
  - end
levels:
  - 1
  - 5
  - 10
```

There is a method for each type: `getStringList`, `getIntegerList`, `getLongList`, `getDoubleList`, `getBooleanList`, `getMapList`... They return an empty list if the path is missing, and they skip the elements that are not of that type and can't be converted to it.

In the file, users can write lists in any of these ways:

```yaml
worlds:
  - overworld
  - nether
levels: [1, 5, 10]
```

```java
System.out.println(yamlFile.getStringList("worlds"));
System.out.println(yamlFile.getIntegerList("levels"));
```

```text
[overworld, nether]
[1, 5, 10]
```

Both are saved in the first form. If you prefer the second one, see [Lists in one line](Custom-Types-and-Representers#lists-in-one-line).

## Changing a list

The typed methods return a **copy**. Change it as you like, and set it again to update the configuration:

```yaml
worlds:
  - overworld
  - nether
```

```java
List<String> worlds = yamlFile.getStringList("worlds");
worlds.add("end");
worlds.remove("nether");

yamlFile.set("worlds", worlds);
```

```yaml
worlds:
  - overworld
  - end
```

`getList` and `get` are different: they return the internal list, so changing it also changes the configuration, and the file when you save. Use them only when you don't know the type of the elements.

## List indexing

You can select one element with its index in brackets. Negative indices count from the end.

```yaml
worlds:
  - overworld
  - nether
  - end
```

```java
System.out.println(yamlFile.getString("worlds[0]"));
System.out.println(yamlFile.getString("worlds[-1]"));
System.out.println(yamlFile.getString("worlds[9]", "none")); // out of bounds
```

```text
overworld
end
none
```

It also works to change the list:

```java
yamlFile.set("worlds[0]", "lobby");   // replace the first element
yamlFile.set("worlds[-1]", "arena");  // add an element to the end
yamlFile.set("worlds[1]", null);      // remove the second element
```

```yaml
worlds:
  - lobby
  - end
  - arena
```

Note that `[-1]` is the last element when you **read**, but it **adds** a new one when you `set` a value. To replace the last element, use its positive index. An index out of bounds is ignored.

Adding and removing needs a list that can grow. Lists loaded from a file always can. If you set a list from code and want to add elements by index later, wrap it: `new ArrayList<>(Arrays.asList(...))`.

## Lists of maps

Each element can have its own keys. Combine the index with the path to read or change them:

```yaml
rewards:
  - item: diamond
    amount: 3
  - item: gold
    amount: 10
```

```java
System.out.println(yamlFile.getString("rewards[0].item"));

yamlFile.set("rewards[1].amount", 20);

for (Map<?, ?> reward : yamlFile.getMapList("rewards")) {
    System.out.println(reward.get("amount") + " x " + reward.get("item"));
}
```

```text
diamond
3 x diamond
20 x gold
```

To create one from code, use a list of `LinkedHashMap`, which keeps the order of the keys:

```java
Map<String, Object> reward = new LinkedHashMap<>();
reward.put("item", "diamond");
reward.put("amount", 3);

List<Map<String, Object>> rewards = new ArrayList<>();
rewards.add(reward);

yamlFile.set("rewards", rewards);
```

```yaml
rewards:
  - item: diamond
    amount: 3
```

If the elements are always of the same kind, consider [saving your own class](Object-Serialization#lists-of-objects) instead.

## Nested lists

```yaml
matrix:
  - [1, 2, 3]
  - [4, 5, 6]
```

```java
System.out.println(yamlFile.getInt("matrix[1][0]"));
```

```text
4
```

## Indexing sections

An index on a section selects one of its keys by position. `[0]` alone is the first key of the file.

```yaml
servers:
  main: 10.0.0.1
  backup: 10.0.0.2
```

```java
System.out.println(yamlFile.getString("servers[0]"));
System.out.println(yamlFile.getString("servers[-1]"));
```

```text
10.0.0.1
10.0.0.2
```

Here `set("servers[-1]", value)` replaces the value of the last key, because a new one would not have a name.

---

Next: [Default Values](Default-Values)
