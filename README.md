# Stargate Mapper v1.1.4

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?style=flat&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/dazzo31)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-dazzo31-orange?style=flat&logo=buymeacoffee&logoColor=white)](https://buymeacoffee.com/dazzo31)

An addon for [Stargate Rewritten](https://sgrewritten.org) that displays stargate portals (and information about them) within mapping plugins:
- [Pl3xMap](https://github.com/granny/Pl3xMap)  
- [Squaremap](https://github.com/jpenilla/squaremap)
- [Dynmap](https://github.com/webbukkit/dynmap)
- [BlueMap](https://github.com/BlueMap-Minecraft/BlueMap)

## Requirements
- **Java 21** (updated for Minecraft 1.21.1+)
- **Spigot/Paper 1.21.1+**
- **[Stargate Rewritten](https://sgrewritten.org/download)** 1.0.0.16+ (required dependency)
- At least one of the supported mapping plugins

## Building from Source

**Important**: This project requires the Stargate API jar to compile. You have two options:

### Option 1: Install Stargate API Locally
1. Download Stargate 1.0.0.16-NIGHTLY or later from [sgrewritten.org](https://sgrewritten.org/download)
2. Install it to your local Maven repository:
```powershell
mvn install:install-file -Dfile=path/to/Stargate-1.0.0.16-NIGHTLY.jar `
-DgroupId=org.sgrewritten -DartifactId=stargate `
-Dversion=1.0.0.16-NIGHTLY -Dpackaging=jar
```

3. Build the project:
```powershell
mvn clean package
```

### Option 2: Build with Stargate in System Scope
If you have the Stargate jar available, you can reference it directly by modifying pom.xml:

```xml
<dependency>
    <groupId>org.sgrewritten</groupId>
    <artifactId>stargate</artifactId>
    <version>1.0.0.16-NIGHTLY</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/lib/Stargate-1.0.0.16-NIGHTLY.jar</systemPath>
</dependency>
```

Then place the Stargate jar in a lib/ folder and build.

## Installation
1. Ensure you have Stargate Rewritten installed
2. Place StargateMapper-1.1.4.jar in your plugins/ folder
3. Install at least one mapping plugin (Dynmap, Pl3xMap, Squaremap, or BlueMap)
4. Restart server

Stargate portals will automatically appear on your server map!

## Changelog

### Version 1.1.4 (September 2026)
- Fixed a BlueMap shutdown error where Stargate Mapper could leave static BlueMap API callbacks registered after plugin disable
- BlueMap callbacks are now unregistered during plugin shutdown
- BlueMap reload handling no longer calls back into the Stargate API while BlueMap is disabling

### Version 1.1.3 (October 2025)
- Updated for Minecraft 1.21.1+ / Spigot 1.21.1
- Java 21 requirement
- Updated Maven compiler plugin to 3.13.0
- Updated plugin.yml api-version to 1.21

### Version 1.1.2
- BlueMap support
- Bug fixes related to updates in stargate core behavior

### Version 1.1.1
- Changed package name
- Updated to latest nightly version of the API
- Fixed some typos

### Version 1.1.0
- Packaged for alpha release

### Version 1.0.2
- Added support for Pl3xmap and Squaremap

### Version 1.0.1
- Updated to the new Stargate Rewritten API
- Project now requires Stargate 1.0.0.14+

### Version 1.0.0
- Initial functionality (Courtesy of Bilicraft)

## Permissions
*(To be added in future version)*

## Configuration
*(To be added in future version)*

## Support
For issues or questions, visit the [Stargate Rewritten](https://sgrewritten.org) community.

---

## 💖 Support & Sponsorship

If Stargate Mapper has helped map your server's portals or saved you time, consider supporting ongoing development:

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor%20on%20GitHub-ea4aaa?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/dazzo31)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/dazzo31)

