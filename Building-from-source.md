# Building from Source

### Standard build
```bash
mvn clean package
```

The compiled JAR will be located in:

```bash
target/PlayTimeManager-<version>.jar
```

### Building with JetsAntiAFKPro support
JetsAntiAFKPro is a paid plugin and cannot be distributed with this project.
If you want to compile PlayTimeManager with JetsAntiAFKPro AFK detection support, follow these steps:

1. Purchase and obtain `JetsAntiAFKPro.jar`
2. Move into the PlayTimeManager folder you cloned
3. Install it into the local Maven repository:
```bash
mvn install:install-file ^
  -Dfile="C:\path\to\JetsAntiAFKPro.jar" ^
  -DgroupId=jetsantiafk ^
  -DartifactId=jetsantiafk ^
  -Dversion=3.8.8 ^
  -Dpackaging=jar
```
> replace `<path/to/JetsAntiAFKPro.jar>` accordingly.

4. Build with the profile:
```bash
mvn clean package -P jetsantiafk
```

> Note: The pre-built releases available on SpigotMC/Modrinth already include
> JetsAntiAFKPro support. You only need to follow the steps above if you are
> compiling from source and want that integration.
