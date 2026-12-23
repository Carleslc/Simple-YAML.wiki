First check that you use the [latest version](https://github.com/Carleslc/Simple-YAML/releases/latest). Many problems with comments were fixed in the 1.8 series.

**The file**

- [The comments disappear when I save](#the-comments-disappear-when-i-save)
- [My changes are not in the file](#my-changes-are-not-in-the-file)
- [The values of a section are gone](#the-values-of-a-section-are-gone)
- [The quotes of my file change](#the-quotes-of-my-file-change)
- [Long texts are split into several lines](#long-texts-are-split-into-several-lines)
- [There are too many blank lines above the comments](#there-are-too-many-blank-lines-above-the-comments)

**The values**

- [A time like 12:30 is read as 750](#a-time-like-1230-is-read-as-750)
- [A key with dots becomes several sections](#a-key-with-dots-becomes-several-sections)
- [A list changes without calling set](#a-list-changes-without-calling-set)
- [UnsupportedOperationException when adding to a list](#unsupportedoperationexception-when-adding-to-a-list)
- [A value is read as DOUBLE=text](#a-value-is-read-as-doubletext)
- [NullPointerException when reading a section](#nullpointerexception-when-reading-a-section)

**Errors when loading**

- [Error messages](#error-messages)

**Dependencies**

- [NoSuchMethodError in org.yaml.snakeyaml](#nosuchmethoderror-in-orgyamlsnakeyaml)
- [ClassNotFoundException or incompatible types with SnakeYAML classes](#classnotfoundexception-or-incompatible-types-with-snakeyaml-classes)
- [Could not find artifact](#could-not-find-artifact)
- [Duplicate class](#duplicate-class)

## The file

### The comments disappear when I save

The file was loaded with `load()` or `createOrLoad()`. Use `loadWithComments()` or `createOrLoadWithComments()`. Also check that:

- You call `setComment` after loading the file. Loading replaces the comments.
- You call `setImplementation` before loading the file. The comments are stored in the implementation.
- The path of the comment has a value. Comments of paths that don't exist are not written.

### My changes are not in the file

Changes are in memory until you call `save()`. If you do call it, you are probably changing one `YamlFile` and saving a different one. Create it once and pass the same object to the classes that need it.

In a Bukkit or Spigot plugin, `getConfig()` returns the configuration of Bukkit, which has nothing to do with your `YamlFile`.

### The values of a section are gone

`createSection` replaces the section with an empty one. See [Creating sections](Paths-and-Sections#creating-sections).

### The quotes of my file change

The original quotes are not remembered. See [For the values of a loaded file](Quote-Styles#for-the-values-of-a-loaded-file). The value is the same with or without quotes.

### Long texts are split into several lines

It's only presentation, the value has no line breaks. You can change the width or disable it, see [Long lines](Options#long-lines).

### There are too many blank lines above the comments

Before version 1.8.8, this happened if several threads wrote comments with `YamlCommentFormat.PRETTY`, even if the files were different. Update to the [latest version](https://github.com/Carleslc/Simple-YAML/releases/latest). See [Threads and many files](Recipes#threads-and-many-files).

## The values

### A time like 12:30 is read as 750

It's a rule of YAML 1.1 for values without quotes. It also happens with `on`, `yes`, `010` or `1.10`. See [YAML values that may surprise you](Values#yaml-values-that-may-surprise-you).

### A key with dots becomes several sections

Change the path separator before loading the file. See [Keys with dots](Paths-and-Sections#keys-with-dots).

### A list changes without calling set

`getList` and `get` return the internal list. Use `getStringList`, `getIntegerList` and so on, which return a copy. See [Changing a list](Lists#changing-a-list).

### UnsupportedOperationException when adding to a list

You are adding an element by index, like `set("list[-1]", value)`, to a list created with `Arrays.asList` or `List.of`. Those lists can't grow. Set it as `new ArrayList<>(Arrays.asList(...))`.

### A value is read as DOUBLE=text

Before version 1.8.9, this happened with the values that have a [quote style](Quote-Styles) if you read them from a section, such as `getSection("a").getString("b")`, or if they were a default value. Update to the [latest version](https://github.com/Carleslc/Simple-YAML/releases/latest).

### NullPointerException when reading a section

`getSection` returns `null` if the path is missing or is not a section. Check that you have loaded the file, and that the path is right. `yamlFile.getKeys(true)` shows all the available paths.

## Error messages

These are the messages of `InvalidConfigurationException`:

| Message | Meaning |
|---|---|
| `while scanning...`, `while parsing...`, `mapping values are not allowed here` | The YAML is not valid. The message has the line and the column. Common causes are tabs instead of spaces, wrong indentation, and special characters without quotes. |
| `Top level is not a Map.` | The file is not a list of keys and values. For example, it's a list (`- a`) or a single text. |
| `expected a single document in the stream` | The file has several YAML documents, separated by `---`. Only one is supported. |
| `Global tag is not allowed` | The file has the name of a Java class (`!!java.util.UUID`), because an object of a type that is not supported was saved. See [Writing a type as a string](Custom-Types-and-Representers#writing-a-type-as-a-string). |
| `Could not deserialize object` | The class of an object (`==`) is not registered. Register it before loading. See [Object Serialization](Object-Serialization). |
| `The incoming YAML document exceeds the limit` | The file is too big. See [Limits](Options#limits-and-duplicate-keys). |

## Dependencies

### NoSuchMethodError in org.yaml.snakeyaml

For example, `NoSuchMethodError: 'void org.yaml.snakeyaml.DumperOptions.setIndentWithIndicator(boolean)'`.

It happens with versions before 1.8.3, when the server or another library loads an older version of SnakeYAML. Velocity and Spigot are common cases. Update Simple-YAML: since 1.8.3 it has its own copy of SnakeYAML, and you can remove the exclusions or relocations that you had for it.

### ClassNotFoundException or incompatible types with SnakeYAML classes

The classes of SnakeYAML used by Simple-YAML are in `org.simpleyaml.configuration.implementation.snakeyaml.lib`. Change your imports of `org.yaml.snakeyaml` to that package.

### Could not find artifact

If the error mentions Maven Central (`repo1.maven.org`), the JitPack repository is missing in your build file. See [Installation](Installation).

If you have the repository, JitPack may be failing for that group id. Try the other one: `com.github.Carleslc.Simple-YAML` or `me.carleslc.Simple-YAML`. If you still have the problem, delete the folder of the library in your local repository (`~/.m2/repository`) and build again.

### Duplicate class

See [Duplicate class errors](Installation#duplicate-class-errors).

## None of these?

Search the [issues](https://github.com/Carleslc/Simple-YAML/issues?q=is%3Aissue), including the closed ones, or [open a new one](https://github.com/Carleslc/Simple-YAML/issues/new). Include the version you use, a short example of your code, the YAML file and the result you expected.
