# Building from Source

### Standard build
```bash
mvn clean package
```

### Building with JetsAntiAFKPro support
JetsAntiAFKPro is a paid plugin and cannot be distributed with this project.
If you want to compile with JetsAntiAFKPro AFK detection support:

1. Purchase and obtain `JetsAntiAFKPro.jar`
2. Install it into the local Maven repository:
```bash
mvn install:install-file -Dfile=<path/to/JetsAntiAFKPro.jar> -DgroupId=jetsantiafk -DartifactId=jetsantiafk -Dversion=<latest-jetsantiafkpro-version> -Dpackaging=jar -DlocalRepositoryPath=local-repo
```
> replace `<path/to/JetsAntiAFKPro.jar>` and `<latest-jetsantiafkpro-version>` accordingly.

3. Build with the profile:
```bash
mvn clean package -P jetsantiafk
```

> Note: The pre-built releases available on SpigotMC/Modrinth already include
> JetsAntiAFKPro support. You only need to follow the steps above if you are
> compiling from source and want that integration.
