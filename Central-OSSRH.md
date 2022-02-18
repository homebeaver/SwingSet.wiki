## Central-OSSRH

Open Source Software (OSS) Repository Hosting (RH) Dienste ermöglichen es, Java Artefakte zentral zu veröffentlichen. Es gibt zentrale Repositories für SCM wie [GitHub](https://de.wikipedia.org/wiki/GitHub), GitLab, Bitbucket oder Gitee. Und es gibt Repositories für binäre Artefakte (jars, ...).

Ein defacto Standard für zentrale binäre Repositories ist das [Maven format](https://search.maven.org/search?q=homebeaver). Ein solches Repository is der [Nexus Repository Manager](https://oss.sonatype.org/) von Sonatype.

### Auf central repo veröffentlichen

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
     * ``[keyserver.ubuntu.com](https://keyserver.ubuntu.com/pks/lookup?search=homebeaver&fingerprint=on&op=index)``
     * ``[keys.openpgp.org](https://keys.openpgp.org/search?q=460F209C92806DD3)``
     * ``pgp.mit.edu``
     
- Näheres zu [PGP](https://de.wikipedia.org/wiki/OpenPGP) unter [central requirements/gpg](https://central.sonatype.org/publish/requirements/gpg/)

#### Upload der Artefakte

Jetzt können die Projekt jars auf den Nexus Repository Manager übertragen werden. Am einfachsten geschieht das per [Maven-Plug_in](https://maven.apache.org/plugins/maven-deploy-plugin/) im Rahmen eines [Maven-Lebenszyklus](https://de.wikipedia.org/wiki/Apache_Maven#Maven-Lebenszyklen_(Lifecycle)). Auch für andere Schritte (Signieren, Compilieren, Testen, Java-doc) gibt es Maven-Plug-In's.

Leider ist es damit noch nicht ganz getan. Abschliessend muss das Projekt auf nexus *released* werden. Dies startet eine umfangreiche formale Prüfung der Artefakte. Unter anderen wird geprüft

- ob java-doc existiert
- ob Sicherheitslücken existieren, Beispiel [verwenden von JUnit4 v4.7-4.13](https://www.opencve.io/cve/CVE-2020-15250)

Schliesslich sind die Artefakte öffentlich, Beispiel [SwingSet3 SwingX 1.6.8](https://search.maven.org/search?q=homebeaver)
