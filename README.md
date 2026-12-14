# netex-parser-java

Library for parsing NeTEx files and looking up entities in an index.

This library is intended to be used with the [Nordic NeTEx profile](https://enturas.atlassian.net/wiki/spaces/PUBLIC/pages/728891481/Nordic+NeTEx+Profile). Other usage may or may not work as you expect.

## Maven Central

[![Maven Central](https://img.shields.io/maven-central/v/org.entur/netex-parser-java)](https://central.sonatype.com/artifact/org.entur/netex-parser-java)

```xml
<dependency>
    <groupId>org.entur</groupId>
    <artifactId>netex-parser-java</artifactId>
    <version>VERSION</version>
</dependency>
```

## Releasing

Pushes to `master` only build. To publish a release to Maven Central, open
[Actions > Release to Maven Central](https://github.com/entur/netex-parser-java/actions/workflows/release.yml),
click **Run workflow** and choose the increment:

| From `1.2.3-SNAPSHOT` | Releases | Next version |
|---|---|---|
| `patch` (default) | 1.2.3 | 1.2.4-SNAPSHOT |
| `minor` | 1.3.0 | 1.3.1-SNAPSHOT |
| `major` | 2.0.0 | 2.0.1-SNAPSHOT |

The workflow commits both versions to `master` and tags the release. Do not change the version in `pom.xml` by hand.

To release a fix for the 3.x line, select the `3.x` branch in **Run workflow**.
