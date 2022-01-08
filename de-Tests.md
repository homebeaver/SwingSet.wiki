## Tests

## SwingSet2

SwingSet2, eigentlich **SwingSet2 demos**, wurde ohne Tests erstellt. Es gibt ein github Projekt, [northern-byte/SwingSet2.Tests](https://github.com/northern-byte/SwingSet2.Tests) mit Tests für SwingSet2. Allerdings werden dort nur die Applets getestet, also die JNLP aka "alte" [Web Start](https://de.wikipedia.org/wiki/Java_Web_Start)-Schnittstelle. Es wird nur ``TableDemo`` getestet.

## SwingSet3

Die Tests sind im maven-dir ``src/test/java`` Es gibt drei Kategorien der Testklassen

- normale JUnit4 Tests : die Klassennamen enden mit "Test". Diese werden bei immer maven install ausgeführt.
- Visual : Klassennamen enden mit "VisualCheck", bzw "VisualTest" (==> wie oben)
- Issue : die Klassennamen enden mit "Issue".

### Visual 

dazu siehe Kommentar der Klasse ``Visual`` :

```java
package org.jdesktop.test.categories;
import ...
/**
 * A category to use on tests that require visual display. 
 * This does not mean that the tests require to be seen, 
 * but that {@link java.awt.GraphicsEnvironment#isHeadless()} must return {@code true}.
 */
@Retention(RetentionPolicy.SOURCE)
@Target({})
public @interface Visual { }
```

### Issue

Kommentar der Klasse ``Issue`` :

A category to use on tests that require demonstrate an issue. These tests are expected to fail until the code in question is fixed. 

Issue is used in preference to ``org.junit.Ignore``, so that automated builds can occasionally run these tests to determine if a fix addresses a known issue. This is often the case when two seemingly unrelated bugs have the same source issue. Solving the second bug resolves both, so we need to know when that happens.
