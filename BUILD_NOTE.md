# Build Note

This project supports Minecraft 1.21.1+ with Java 21.

## Unable to Build Automatically

The Stargate API dependency (org.sgrewritten:stargate:1.0.0.16-NIGHTLY) is not available in public Maven repositories.

To build this project, you must:

1. Download Stargate Rewritten from https://sgrewritten.org/download
2. Install it to your local Maven repository:
   ```
   mvn install:install-file -Dfile=Stargate-X.X.X.jar -DgroupId=org.sgrewritten -DartifactId=stargate -Dversion=1.0.0.16-NIGHTLY -Dpackaging=jar
   ```
3. Then build normally:
   ```
   mvn clean package
   ```

## Changes Made

- ✅ Updated to Java 21
- ✅ Updated Spigot API to 1.21.1-R0.1-SNAPSHOT  
- ✅ Updated plugin.yml api-version to 1.21
- ✅ Updated Maven compiler plugin to 3.13.0
- ✅ Updated README.md with build instructions
- ✅ Version bumped to 1.1.4
- ✅ Fixed BlueMap shutdown callback cleanup

The source code is ready for Minecraft 1.21.1, but requires the Stargate dependency to compile.

## Alternative

If you have access to a pre-built Stargate jar, you can use system scope:

1. Create a lib/ directory
2. Place Stargate-1.0.0.16-NIGHTLY.jar in it
3. Update pom.xml dependency to use system scope pointing to that jar

