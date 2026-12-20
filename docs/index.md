---
description: Open source Java libraries by Maxim Butov, Apache License 2.0.
---

# sugar-cubes

Open source Java libraries by [Maxim Butov](https://mbutov.github.io), Apache License 2.0.

## Sugar Cubes Cloner

Deep cloning of Java object graphs: shared references and cycles, records, JDK collections, your classes without any
code in them.
Fast, thread safe, Java 8 to 28.

```java
Order copy = Cloners.clone(order);
```

* [Documentation](https://sugar-cubes.github.io/sugar-cubes-cloner/): getting started, configuration, JDK types,
  limitations, troubleshooting
* [GitHub](https://github.com/sugar-cubes/sugar-cubes-cloner): sources, issues, changelog
* [Maven Central](https://central.sonatype.com/artifact/io.github.sugar-cubes/sugar-cubes-cloner):
  `io.github.sugar-cubes:sugar-cubes-cloner`
* [llms.txt](https://sugar-cubes.github.io/sugar-cubes-cloner/llms.txt): notes for coding agents
