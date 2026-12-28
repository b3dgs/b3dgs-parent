# B3DGS Parent

[![Build](https://img.shields.io/github/actions/workflow/status/b3dgs/b3dgs-parent/ci-cd.yml?branch=main&label=build&logo=github)](https://github.com/b3dgs/b3dgs-parent/actions/workflows/ci-cd.yml?query=branch%3Amain)
[![Version](https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fb3dgs%2Fb3dgs-parent%2Fmain%2Fpom.xml&query=%2F*%5Blocal-name%28%29%3D%27project%27%5D%2F*%5Blocal-name%28%29%3D%27version%27%5D&label=version&color=yellow)](https://github.com/b3dgs/b3dgs-parent/releases)
[![Maven Central](https://maven-badges.sml.io/maven-central/com.b3dgs/b3dgs-parent/badge.svg)](https://maven-badges.sml.io/maven-central/com.b3dgs/b3dgs-parent)
[![Java](https://img.shields.io/badge/Java-21%2B-orange?logo=openjdk&logoColor=white)](#content)
[![License](https://img.shields.io/github/license/b3dgs/b3dgs-parent)](LICENSE)

[![Quality gate](https://img.shields.io/sonar/quality_gate/b3dgs_b3dgs-parent?server=https%3A%2F%2Fsonarcloud.io&logo=sonarqubecloud)](https://sonarcloud.io/summary/overall?id=b3dgs_b3dgs-parent)

Parent POM of the B3DGS Java projects. It holds what every project shares, and nothing a single project needs alone.

## Content

- **Java level:** class files of Java 21 (`jdk.version`, used as the compiler release); a project or a module sets another value.
- **Tests:** JUnit Jupiter in test scope (`junit.version`), run by Surefire with the JaCoCo agent; the coverage is written as an XML report.
- **Checkstyle:** the rules, the license header and the suppressions of [b3dgs-buildtools](https://github.com/b3dgs/b3dgs-buildtools), checked on `src/main/java` in the `validate` phase; an error fails the build.
- **Artifacts:** sources and Javadoc JARs attached in the `verify` phase, as Maven Central requires.
- **Maven:** 3.9.0 or later, checked by the enforcer plugin; the version of every plugin of the build is fixed here.
- **Package dependency rule:** `radial-encapsulation-maven-plugin` is configured (`radial.base-package`) but not enabled: a project that wants the rule declares the plugin.
- **Profile `sonar`:** runs the Sonar analysis in the `verify` phase; the host, the organization and the project key are given on the command line, the token in the environment variable `SONAR_TOKEN`, which the scanner reads (never `-Dsonar.token`: the process list and the error messages would show it).
- **Profile `sign`:** signs the artifacts with GPG and publishes them to the Sonatype Central portal, snapshots to its snapshot repository. The credentials are those of the server `sonatype-central` in the Maven settings (not `central`, whose credentials Maven sends only to Maven Central itself).

## Usage

```xml
<parent>
    <groupId>com.b3dgs</groupId>
    <artifactId>b3dgs-parent</artifactId>
    <version>3.0.0-SNAPSHOT</version>
    <relativePath />
</parent>
```

A snapshot version of the parent is resolved from the Sonatype Central snapshot repository, which the project must declare itself, because Maven reads the parent before the repositories the parent declares:

```xml
<repositories>
    <repository>
        <id>snapshots</id>
        <url>https://central.sonatype.com/repository/maven-snapshots</url>
        <releases>
            <enabled>false</enabled>
        </releases>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
    </repository>
</repositories>
```
