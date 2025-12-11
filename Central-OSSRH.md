## Central-OSSRH

Open Source Software (OSS) Repository Hosting (RH) Dienste ermöglichen es, Java Artefakte zentral zu veröffentlichen. Es gibt zentrale Repositories für SCM wie [GitHub](https://de.wikipedia.org/wiki/GitHub), GitLab, Bitbucket oder Gitee. Und es gibt Repositories für binäre Artefakte (jars, ...).

Ein defacto Standard für zentrale binäre Repositories ist das [Maven format](https://search.maven.org/search?q=homebeaver). Ein solches Repository is der [Nexus Repository Manager](https://oss.sonatype.org/) von Sonatype. Am 30.Juni 2025 wurden bei [Nexus OSSRH die Lichter ausgemacht](https://central.sonatype.org/pages/ossrh-eol/#ossrh-sunset). Der neue Server heißt [Maven Central](https://central.sonatype.com/).

### Auf maven central repo veröffentlichen
- mein Zugang wurde aus Nexus OSSRH zu Maven Central migriert
- für maven central muss ich ein [user token](https://central.sonatype.org/publish/generate-portal-token/) generieren
- ``GroupID`` ist unverändert ``io.github.homebeaver``

#### maven-gpg-plugin
- Signieren der Artefakte mit ``gpg`` bleibt ebenfalls unverändert, allerdings habe ich jetzt mehrere Schlüsselpaare und gpg nutzt immer den ersten Schlüssen, den es findet: _the default key is the first key found in the secret keyring_. Ändern dieser Voreinstellung ist mit `--local-user` möglich : _it overrides this option_ (die Bezeichnung der Option is irreführend). So geht es per `maven-gpg-plugin`:

```xml
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-gpg-plugin</artifactId>
        <version>3.2.8</version>
        <executions>
          <execution>
            <phase>verify</phase>
            <goals>
              <goal>sign</goal>
            </goals>
            <configuration>
            <!-- keyname maps to gpg option local-user -->
              <keyname>0x90E058F7</keyname>
            </configuration>
          </execution>
        </executions>
      </plugin>
```

Die sensiblen Informationen stehen nicht im `pom.xml` sondern in `settings.xml`.

#### Upload der Artefakte mit central-publishing-maven-plugin

Jetzt können die Projekt jars zum maven central Repository Manager übertragen werden. Allerdings mit einem anderen plugin als bisher.

```xml
	  <plugin>
	    <groupId>io.github.mavenplugins</groupId>
	    <artifactId>central-publishing-maven-plugin</artifactId>
	    <version>1.1.1</version>
	    <extensions>true</extensions>
	    <configuration>
	      <publishingServerId>central</publishingServerId>
	    </configuration>
	  </plugin>
```

Das Veröffentlichen geschieht dann auf dem [Maven Central Server - Publishing](https://central.sonatype.org/publish/publish-portal-guide/#introduction). _Deployment will require manual publishing._

### Auf central repo veröffentlichen (obsolet)

Einen Leitfaden für die Veröffentlichung auf nexus central gibt es unter [central publish-guide](https://central.sonatype.org/publish/publish-guide/). Hier eine Zusammenfassung der Schritte

#### Erstellen einer ``GroupID``

- für OSS wird ein öffentliches SCM Repo vorausgesetzt, also Beispielsweise [github](https://github.com/homebeaver)
- zum Bereitstellen einer ``GroupID`` muss man sich auf [sonatype JIRA](https://issues.sonatype.org/) registrieren, ...
- damit man ein Ticket für ein neues Projekt (das ist die ``GroupID``) erstellen kann
- Bei der Bearbeitung dieses Ticket wird verifiziert, dass man der Besitzer des OSS Source Repos ist
- Das Ergebnis sollte eine Nachricht in dieser Art sein:

*Congratulations! Welcome to the Central Repository! ``io.github.homebeaver`` has been prepared ...*

#### Erstellen einer Signatur zum Signieren der Artefakte

Öffentliche Artifakte müssen sicherstellen, dass sie vom ursprünglichen Ersteller stammen. Daher werden nur signierte Artefakte akzeptiert. Zu diesem Thema siehe [gpg4win](https://www.gpg4win.org/) oder andere Software.

- der öffentliche Schlüssel muss auf einem der drei key server veröffentlicht werden:
     * [keyserver.ubuntu.com](https://keyserver.ubuntu.com/pks/lookup?search=homebeaver&fingerprint=on&op=index)
     * [keys.openpgp.org](https://keys.openpgp.org/search?q=460F209C92806DD3)
     * ``pgp.mit.edu`` - wurde abgeschaltet
     
- Näheres zu [PGP](https://de.wikipedia.org/wiki/OpenPGP) unter [central requirements/gpg](https://central.sonatype.org/publish/requirements/gpg/)

#### Upload der Artefakte

Jetzt können die Projekt jars auf den Nexus Repository Manager übertragen werden. Am einfachsten geschieht das per [Maven-Plug_in](https://maven.apache.org/plugins/maven-deploy-plugin/) im Rahmen eines [Maven-Lebenszyklus](https://de.wikipedia.org/wiki/Apache_Maven#Maven-Lebenszyklen_(Lifecycle)). Auch für andere Schritte (Signieren, Compilieren, Testen, Java-doc) gibt es Maven-Plug-In's.

Leider ist es damit noch nicht ganz getan. Abschliessend muss das Projekt auf nexus *released* werden. Dies startet eine umfangreiche formale Prüfung der Artefakte. Unter anderen wird geprüft

- ob java-doc existiert
- ob Sicherheitslücken existieren, Beispiel [verwenden von JUnit4 v4.7-4.13](https://www.opencve.io/cve/CVE-2020-15250)

Schliesslich sind die Artefakte öffentlich (nach einer Vezögerung), Beispiel [SwingSet3 SwingX 1.6.8](https://search.maven.org/search?q=homebeaver)

#### nexus-staging-maven-plugin Verzögerung

So wird es konfiguriert [Doku:distribution-management-and-authentication](https://central.sonatype.org/publish/publish-maven/#distribution-management-and-authentication)
:

```xml
	  <plugin>
	    <groupId>org.sonatype.plugins</groupId>
	    <artifactId>nexus-staging-maven-plugin</artifactId>
	    <version>1.6.13</version>
	    <extensions>true</extensions>
	    <configuration>
	      <serverId>ossrh</serverId>
	      <nexusUrl>https://s01.oss.sonatype.org/</nexusUrl>
	      <autoReleaseAfterClose>true</autoReleaseAfterClose>
	    </configuration>
	  </plugin>
```

Seit version 1.6.13 funktioniert das `autoReleaseAfterClose`. Am Ende von `deploy` bekommt man die Nachricht, dass Upload beendet ist und das repository *released* wurde:

```
[INFO]  * Upload of locally staged artifacts finished.
...
[INFO] Remote staged 1 repositories, finished with success.
[INFO] Remote staging repositories are being released...

Waiting for operation to complete...
[INFO] Remote staging repositories released.
```

Die [Verzögerung](https://groups.google.com/a/glists.sonatype.com/g/nexus-users/c/ZioC83k36mY) bevor die jars unter [mvnrepository.com](https://mvnrepository.com/) sichtbar werden kann sogar Tage dauern! Unter [repo1.maven.org](https://repo1.maven.org/maven2/io/github/homebeaver/) kann man sie aber sofort sehen.
