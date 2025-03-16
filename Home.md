Welcome to the Oblivion wiki!

### Getting Started

If you're only on Forge or only on Fabric, I recommend just obtaining the artifact from Modrinth maven.

If you need access to the common artifact (3.0.0+), continue reading this section. We don't yet have a maven, but we can pretend that Github releases is one:
```gradle
repositories {
  ivy {
        name "VoidLeech Forge Releases"
        url 'https://github.com/'
        patternLayout {
            artifact "/[organisation]/[module]/releases/download/forge-${minecraft_version}-${oblivion_version}/[revision].jar"
        }
        metadataSources { artifact() }
    }
  ivy {
        name "VoidLeech Fabric Releases"
        url 'https://github.com/'
        patternLayout {
            artifact "/[organisation]/[module]/releases/download/fabric-${minecraft_version}-${oblivion_version}/[revision].jar"
        }
        metadataSources { artifact() }
    }
  ivy {
        name "VoidLeech Common Releases"
        url 'https://github.com/'
        patternLayout {
            artifact "/[organisation]/[module]/releases/download/common-${minecraft_version}-${oblivion_version}/[revision].jar"
        }
        metadataSources { artifact() }
    }
}

dependencies {
  // Forge
  implementation fg.deobf("VoidLeech:Oblivion:oblivion_api-forge-${minecraft_version}-${oblivion_version}")
  // Fabric
  modImplementation "VoidLeech:Oblivion:oblivion_api-fabric-${minecraft_version}-${oblivion_version}"
  // Common
  compileOnly "VoidLeech:Oblivion:oblivion_api-common-${minecraft_version}-${oblivion_version}"
}
```

### Features

Most of the api should really speak for itself, but adding [signs](Signs) or [boats](Boats) needs some extra setup.