
- BOM (Bill Of Materials): define dependency versions and conflict resolution configurations
- Root project: define build configurations that would be inherited by any other module
- Kukumo API: minimum interface to be required by plugins
- Kukumo Core: testing engine and built-in contributions (data types, Gherkin support, etc)
- Kukumo LSP: language server protocol implementation

Every module in this project should use the root pom as parent and the bom as dependecy:

```xml
    <parent>
        <groupId>es.iti.kukumo</groupId>
        <artifactId>kukumo-project</artifactId>
        <version>${revision}</version>
        <relativePath>../../pom.xml</relativePath>
    </parent>
    ...
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>es.iti.kukumo</groupId>
                <artifactId>kukumo-bom</artifactId>
                <version>${revision}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>
```

Since the dependency versions are centralized in the bom file, version should **not** be present when declaring a dependency for a module. In case of dependencies not present in the bom, update the bom with the new dependency prior to include it in the module pom:

```xml
        <dependency>
            <groupId>commons-cli</groupId>
            <artifactId>commons-cli</artifactId>
        </dependency>
```

