## Einführung

Dieser Abbildung zeigt den Entwicklungs-und Testprozess Schritt für Schritt und verdeutlicht die Schnittstellenfunktionen zu allen Anwendungen, Werkzeugen und dem Anforderungsmanagement:

![](https://i.imgsafe.org/3c4eb8ec86.png)


## Implementierung

Sie werden mit dieser Wiki lernen wie man ein Java Projekt mit hilfe von **JUnit testet**, mit **GitHub Versioniert** und anschließen mit **Jenkins die Änderungsmanagement durchführt**.

* **Schritt 1**: Anforderungen Ermittel und Dokumentieren <br/>
Die Webanwendung **GitHub** bietet für jedes angelegtes Projekt ein **Wiki**, was sehr wichtig für jeglicher Form der Dokumentation ist (Dokumentation der Anforderungen usw.)

* **Schritt 2**: Anforderungen Implementieren und Testen <br/>
Nach Ermittlung von Anforderungen und Dokumentation des Projekts, müssen die implementiert werden. Dafür benötigen man Sie die Entwicklungsumgebung **Ecplise** zu benutzen. 
In Eclipse müssen für jedes Projekt, **Apache Maven** und das Testtool **JUnit** integriert werden.
Um ein neuen Maven Projekt zu erstellen: **-> File -> New -> Other -> Maven Project**.
Nun brauchen Sie den Java Build Path anzugeben: **Rechtsklick auf das Projketordner -> Properties -> Java Build Path**, hier auf **Add External JARs/Add Lybraries** klicken und die JUnit Library auswählen.

![](https://i.imgsafe.org/8deabc2651.png)

Gegebenfalls uberprüfen ob **Java Development Kit** und **Java Runtime Environment** integriert sind: 
**Rechtsklick auf das Projketordner -> Properties -> Project Facets**.

![](https://i.imgsafe.org/8df2586b61.png)

Um ein JUnit Test durchzuführen, das Package JUnit im Projekt Importieren: **import org.junit.*** , und **@Test** vor den zu Testenden Funktion hinschreiben


* **Schritt 3**: Versionierung (Github) <br/>
aaaaaaaaaaaaaa

* **Schritt 4**: Build-und Änderungsmanagement (Jenkins) <br/>
aaaaaaaaaaaa



## Quellen

* Samuel Hille - "Software-Testumgebungen für Infomatiklabore" - Bachelorarbeit SPB WS 15/16
* https://github.com/
* https://jenkins.io/
* http://junit.org/junit4/
* https://maven.apache.org/
* https://eclipse.org/

