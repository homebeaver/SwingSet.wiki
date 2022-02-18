## Central-OSSRH

Open Source Software (OSS) Repository Hosting (RH) Dienste ermöglichen es, Java Artefakte zentral zu veröffentlichen. Es gibt zentrale Repositories für SCM wie [GitHub](https://de.wikipedia.org/wiki/GitHub), GitLab, Bitbucket oder Gitee. Und es gibt Repositories für binäre Artefakte (jars, ...).

Ein defacto Standard für zentrale binäre Repositories ist das [Maven format](https://search.maven.org/search?q=homebeaver). Ein solches Repository is der [Nexus Repository Manager](https://oss.sonatype.org/) von Sonatype.

### Auf central repo veröffentlichen

Einen Leitfaden für die Veröffentlichung auf nexus central gibt es unter [central publish-guide](https://central.sonatype.org/publish/publish-guide/). Hier eine Zusammenfassung der Schritte

#### Erstellen einer ``GroupID``

- für OSS wird ein öffentliches SCM Repo vorausgesetzt, also Beispielsweise [github](https://github.com/homebeaver)
- zum Bereitstellen einer ``GroupID`` muss man sich auf [sonatype JIRA](https://issues.sonatype.org/) registrieren
- damit man ein Ticket für ein neues Projekt (das ist die ``GroupID``) erstellen kann
- Bei der Bearbeitung dieses Ticket wird verifiziert, dass man der Besitzer des OSS Source Repos ist
- Das Ergebnis sollte eine Nachricht in dieser Art sein:

*Congratulations! Welcome to the Central Repository! ``io.github.homebeaver`` has been prepared ...*

#### Erstellen einer Signatur zum Signieren der Artefacte

Öffentliche Artifakte müssen sicherstellen, dass sie vom ursprünglichen Ersteller stammen. Daher werden nur signierte Artefakte akzeptiort. Zu diesem Thema siehe [gpg4win](https://www.gpg4win.org/) oder andere Software.

- der öffentliche Schlüssel muss auf einem der drei key server veröffentlicht werden:
     * keyserver.ubuntu.com
     * keys.openpgp.org
     * pgp.mit.edu
     
- Näheres zu GPG auf [central requirements/gpg](https://central.sonatype.org/publish/requirements/gpg/)

#### Upload der Artefakte

Jetzt können die Projekt jars auf den Nexus Repository Manager übertragen werden. Am einfachsten geschieht das per [Maven-Plug](https://maven.apache.org/plugins/maven-deploy-plugin/) im Rahmen eines [Maven-Lebenszyklus](https://de.wikipedia.org/wiki/Apache_Maven#Maven-Lebenszyklen_(Lifecycle)). Auch für andere Schritte (Signieren, Compilieren, Testen, Java-doc) gibt es maven-Plug-ins.
