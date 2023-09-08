## projects

The SwingSet3 aka swingx-Project consists of 11 modules and a demos subproject, which is not maven. All subdirs are prefix by ``swingx-``, e.g. ``swingx-core``, ``swingx-demos``.
 
```xml
  <groupId>io.github.homebeaver</groupId>
  <artifactId>swingset3</artifactId>
  <version>1.7.5</version>
  <packaging>pom</packaging> <!-- multi-module project -->
  <modules>
    <module>swingx-mavensupport</module>
    <module>swingx-testsupport</module>
    <module>swingx-common</module>
    <module>swingx-autocomplete</module>
    <module>swingx-action</module>
    <module>swingx-painters</module>
    <module>swingx-graphics</module>
    <module>swingx-mapviewer</module>
    <module>swingx-plaf</module>
    <module>swingx-core</module>
    <module>swingx-beaninfo</module>
  </modules>
```

## dependences (external)
* to jar ``metainf-services``:

```xml
  <dependencies>
    <dependency>
      <!-- this is an external source dependency for building ServiceLoader 
        service files marking optional so we do not export this source only dependency 
        to our consumers specify here to ensure that file movement maintains correct 
        services across all modules -->
      <groupId>org.kohsuke.metainf-services</groupId>
      <artifactId>metainf-services</artifactId>
      <version>1.8</version>
      <type>jar</type>
      <scope>compile</scope>
      <optional>true</optional>
    </dependency>
  </dependencies>
```

## dependences (internal)

Project name without prefix

- ``common`` : Code common to all SwingX modules. Package  ``org.jdesktop.beans`` contains classes to extend the functionality defined in the ``java.beans``. Package ``org.jdesktop.swingx.util`` contains utility API required by Swing Application Framework (JDNC's Swing Extensions).

- ``core``
     * ``action`` : Action Framework.
     * ``autocomplete`` : functionality for text components and combo boxes.
         * ``common``
     * ``plaf`` : Pluggable Look and Feel Support.
         * ``common``
         * ``painters``
     * ``graphics`` : Utilities for working with Java2D.
         * ``common``
     * ``painters``
         * ``common``
         * ``mavensupport``
     * ``mavensupport``

- ``mapviewer``
     * ``common``
     * ``painters``
 
Not in target lib:
- ``beaninfo``
- ``all`` : to aggregate all modules into a single jar artifact.
- ``testsupport`` : classes to support testing. Classes contained in this module are for internal use only.

## demos

``swingx-demos`` subproject initially was not maven nature. From v1.6.9 (Jul 2022) it is. It consists of two modules aka subdirs: ``swingx-demos-swingxset`` and ``swingx-demos-content``.

``demos`` depends on jars:
- beansbinding : ``org.jdesktop.**``
- bsaf : ``org.jdesktop.application.**`` // BSAF== Better Swing Application Framework
- forms : ``com.jgoodies.forms.**`` // helps layout + implement Panel
- jnlp : Java Network Launching Protocol / Java Web Start
- timingframework 1.0 // es gibt v7.2.0 mit src
- trident : ``org.pushingpixels.trident.**``

For actual dependences see pom or [here](https://mvnrepository.com/artifact/io.github.homebeaver/swingset3-demos/1.7.5)