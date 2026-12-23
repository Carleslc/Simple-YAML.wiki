Simple-YAML needs Java 8 or newer. It is published on [JitPack](https://jitpack.io/#Carleslc/Simple-YAML), so you have to add that repository along with the dependency.

## Maven

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.Carleslc.Simple-YAML</groupId>
        <artifactId>Simple-Yaml</artifactId>
        <version>1.8.9</version>
    </dependency>
</dependencies>
```

## Gradle

Groovy (`build.gradle`):

```gradle
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.Carleslc.Simple-YAML:Simple-Yaml:1.8.9'
}
```

Kotlin (`build.gradle.kts`):

```kotlin
repositories {
    mavenCentral()
    maven("https://jitpack.io")
}

dependencies {
    implementation("com.github.Carleslc.Simple-YAML:Simple-Yaml:1.8.9")
}
```

`me.carleslc.Simple-YAML` is also a valid group id, for Maven and Gradle. If JitPack cannot find an artifact with one of them, try the other.

## Without a build tool

Download `Simple-Yaml-1.8.9.jar` from the [latest release](https://github.com/Carleslc/Simple-YAML/releases/latest) and add it to the classpath of your project. It has everything it needs inside, SnakeYAML included.

## Modules

| Artifact | Use it for |
|---|---|
| `Simple-Yaml` | YAML files. This is the one you want in most cases, and it already includes the other one. |
| `Simple-Configuration` | The configuration API only, without YAML or SnakeYAML. See [Other File Formats](Other-File-Formats). |

## SnakeYAML is bundled

Simple-YAML uses [SnakeYAML](https://codeberg.org/snakeyaml/snakeyaml) underneath. Since version 1.8.3 its classes are relocated inside the jar, from `org.yaml.snakeyaml` to:

```text
org.simpleyaml.configuration.implementation.snakeyaml.lib
```

This has two consequences:

- Simple-YAML does not conflict with the SnakeYAML version of your application or your server (Spigot, Velocity...). You don't need to relocate it yourself.
- If you use SnakeYAML classes along with Simple-YAML, such as `DumperOptions`, import them from the relocated package. See [YAML Implementations](YAML-Implementations).

## Plugins and other shaded jars

If your program is loaded by another one, like a Minecraft plugin, Simple-YAML has to be inside your jar. With Maven, use the [shade plugin](https://maven.apache.org/plugins/maven-shade-plugin/). Relocating `org.simpleyaml` to a package of your own is optional, but it avoids sharing classes with other plugins that include a different version.

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.6.2</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <relocations>
                    <relocation>
                        <pattern>org.simpleyaml</pattern>
                        <shadedPattern>com.example.myplugin.libs.simpleyaml</shadedPattern>
                    </relocation>
                </relocations>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Your code keeps importing `org.simpleyaml`. The shade plugin changes the packages when it builds the jar.

## Duplicate class errors

Android builds, and other tools that check for repeated classes, may fail with `Duplicate class org.simpleyaml.configuration.Configuration`. The `Simple-Yaml` jar already includes the classes of `Simple-Configuration`, so the transitive dependencies can be left out:

```gradle
dependencies {
    implementation('com.github.Carleslc.Simple-YAML:Simple-Yaml:1.8.9') {
        transitive = false
    }
}
```

---

Next: [Getting Started](Getting-Started)
