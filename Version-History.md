Main changes of each version, with links to the pages that explain them. The full list is in the [releases](https://github.com/Carleslc/Simple-YAML/releases).

| Version | Date | Highlights |
|---|---|---|
| [1.8.9](https://github.com/Carleslc/Simple-YAML/releases/tag/1.8.9) | December 2026 | [`getObject`](Object-Serialization#reading-objects) and [`isSection`](Paths-and-Sections#checking-what-is-there). Fixes reading values with a [quote style](Quote-Styles) from sections, defaults and lists. |
| [1.8.8](https://github.com/Carleslc/Simple-YAML/releases/tag/1.8.8) | December 2026 | [Enums](Values#enums): `getEnum` and `isEnum`. Enums are saved by name. Each file has its own [comment format](Comment-Formatting#change-the-format-in-use). [`load`](Recipes#reloading) removes the previous values. |
| [1.8.7](https://github.com/Carleslc/Simple-YAML/releases/tag/1.8.7) | December 2026 | Fixes for comments in long and multiline values, and for indices in lists that come from the defaults. |
| [1.8.6](https://github.com/Carleslc/Simple-YAML/releases/tag/1.8.6) | December 2026 | `getSection`. Many fixes for comments in lists and for [list indexing](Lists#list-indexing). Files always use `\n` as line break. |
| [1.8.5](https://github.com/Carleslc/Simple-YAML/releases/tag/1.8.5) | July 2026 | `getCharacter`, `getByte`, `getShort` and `getFloat`. Fixes the corruption of long list elements when saving with comments. |
| [1.8.4](https://github.com/Carleslc/Simple-YAML/releases/tag/1.8.4) | April 2023 | SnakeYAML 2.0, which fixes known vulnerabilities. |
| [1.8.3](https://github.com/Carleslc/Simple-YAML/releases/tag/1.8.3) | November 2022 | SnakeYAML is [bundled in its own package](Installation#snakeyaml-is-bundled), to avoid conflicts. |
| [1.8.1](https://github.com/Carleslc/Simple-YAML/releases/tag/1.8.1) | August 2022 | Fixes files that only have defaults, and duplicated headers. |
| [1.8](https://github.com/Carleslc/Simple-YAML/releases/tag/1.8) | March 2022 | [Comment formats](Comment-Formatting), [path builder](Path-Builder), [quote styles](Quote-Styles), [list indexing](Lists#list-indexing), footer and [custom implementations](YAML-Implementations). |
| [1.7.3](https://github.com/Carleslc/Simple-YAML/releases/tag/1.7.3) | February 2022 | [`indentList`](Options#indentation). |
| [1.7.1](https://github.com/Carleslc/Simple-YAML/releases/tag/1.7.1) | August 2020 | Loading from readers, streams, `URL` and `URI`. `save` also saves the comments. |
| [1.7](https://github.com/Carleslc/Simple-YAML/releases/tag/1.7) | July 2020 | [Two modules](Installation#modules): `Simple-Yaml` and `Simple-Configuration`. |
| [1.6.1](https://github.com/Carleslc/Simple-YAML/releases/tag/1.6.1) | July 2020 | UTF-8 and `copyDefaults(true)` by default. |
| [1.6](https://github.com/Carleslc/Simple-YAML/releases/tag/1.6) | July 2020 | Reading comments from code. |
| [1.5](https://github.com/Carleslc/Simple-YAML/releases/tag/1.5) | July 2020 | Side comments. Writing comments from code. |

## Upgrading

### To 1.8.3 or newer

- If you import SnakeYAML classes to configure the implementation, change `org.yaml.snakeyaml` to `org.simpleyaml.configuration.implementation.snakeyaml.lib`.
- Remove the relocations and exclusions of SnakeYAML that you added to avoid conflicts.
- Since 1.8.4, a custom `SnakeYamlRepresenter` receives the `DumperOptions` in its constructor, and a custom `SnakeYamlConstructor` receives the `LoaderOptions`.

### To 1.8

- The header is now only the first comment of the file, up to the first blank line. Before, it was everything above the first key. A comment without a blank line below belongs to the first key.
- `loadConfiguration(Reader)` and `loadConfiguration(InputStream)` are deprecated. Pass a lambda instead: change `YamlFile.loadConfiguration(new FileInputStream(file))` to `YamlFile.loadConfiguration(() -> new FileInputStream(file))`.
- `\` before the path separator now escapes it. If you have keys that end with `\`, check your paths.

### To 1.7.1

- `saveWithComments` and `saveToStringWithComments` were removed. Use `save` and `saveToString`, which write the comments if the file was loaded with them.

Some answers in old issues still mention these methods.
