## Einführung

Dieser Abbildung zeigt den Entwicklungs-und Testprozess Schritt für Schritt und verdeutlicht die Schnittstellenfunktionen zu allen Anwendungen, Werkzeugen und dem Anforderungsmanagement:

![](https://i.imgsafe.org/3c4eb8ec86.png)


## Implementierung

Sie werden mit dieser Wiki lernen wie man ein Java Projekt mit hilfe von **JUnit testet**, mit **GitHub Versioniert** und anschließen mit **Jenkins die Änderungsmanagement durchführt**. 

* **Schritt 1**: Anforderungen Ermittel und Dokumentieren (GitHub) <br/>
Die Webanwendung **GitHub** bietet für jedes angelegtes Projekt ein **Wiki**, was sehr wichtig für jeglicher Form der Dokumentation ist (Dokumentation der Anforderungen usw.). 
Erstellen Sie jetzt ein GitHub Repository mit ein Projekt (GitHub Projektname soll das gleiche wie das Eclipse Projektname sein) und schreiben Sie die dazugehörigen Projektanforderungen in der Wiki. Gleich nach der Erstellung von der Repository, wird ein **HTTPS/SSH Link** erscheinen. Notieren Sie den Link, da es später für die Integration von Eclipse Projekt notwendig sein wird.

![](https://i.imgsafe.org/8ec77bf253.png)

* **Schritt 2**: Anforderungen Implementieren und Testen (Eclipse, JUnit) <br/>
Nach Ermittlung von Anforderungen und Dokumentation des Projekts, müssen die implementiert werden. Dafür benötigen man Sie die Entwicklungsumgebung **Ecplise** zu benutzen. 
In Eclipse müssen für jedes Projekt, **Apache Maven** und das Testtool **JUnit** integriert werden.
Um ein neuen Maven Projekt zu erstellen: **-> File -> New -> Other -> Maven Project**.
Nun brauchen Sie den Java Build Path anzugeben: **Rechtsklick auf das Projketordner -> Properties -> Java Build Path**, hier auf **Add External JARs/Add Lybraries** klicken und die JUnit Library auswählen.

![](https://i.imgsafe.org/8deabc2651.png)

Gegebenfalls uberprüfen ob **Java Development Kit** und **Java Runtime Environment** integriert sind: 
**Rechtsklick auf das Projketordner -> Properties -> Project Facets**.

![](https://i.imgsafe.org/8df2586b61.png)

Um ein JUnit Test durchzuführen, das Package JUnit im Projekt Importieren: **import org.junit.*** , und **@Test** vor der gewünschte Funktion hinschreiben (**Window -> Show View -> Other -> Java -> JUnit**)

* **Schritt 3**: Versionierung (Eclipse, Github) <br/>
Das erstellte Maven-Projekt muss jetzt mit dem GitHub Server geteilt werden, um die Versionierung zu ermöglichen.
Auf dem Projekt: **Rechtsklick -> Team -> Share Project**:

![](https://i.imgsafe.org/8f3e78ddd6.png)

dann auf: **Git -> Create Repository -> Finish**. Nachdem die Repository erstell wurde, müssen wir das erste "**Commit**" durchführen: **Rechtsklick -> Team -> Commit**. Hier bitte die gewünschten Dateien auswählen ("gitignore" Dateien nicht auswählen) und Kommentieren, anschließend auf **Commit** klicken. 
Jetzt mit **Rechtsklick -> Team -> Show in Repositories View** können Sie die Geteilte Dateien ansehen. Um den "**Push**" zu konfigurieren, Rechtsklick auf das Ordner "**Remote**" und "**Create Remote**" auswählen. Einfach auf "Ok" klicken und für URI auf "Change" klicken.

![](https://i.imgsafe.org/8ffcfa369f.png)

Für URI bitte das **Link** für das GitHub Repository eingeben (Schritt 1), **Host: github.com**, sowie **Benutzername** und **Password** (GitHub Account). Anschließend auf **Finish** und **Push** klicken.
Wenn Sie jetzt auf Ihre Github Repository zugreifen werden Sie das neulich gepushtes Projekt finden. 
Das Projekt und die zugehörigen Dateien sind jetzt mit GitHub geteilt worden, dass ermöglicht auf das Projekt Inhalte über GitHub zuzugreifen, die Versionierung des Projektes zu pflegen, Änderung an Code vorzunehmen und das Wiki zu aktualisieren.

* **Schritt 4**: Build-und Änderungsmanagement (Jenkins CI-Server, GitHub) <br/>
Durch Jenkins kann man den Projektstatus stets überwachen. Dank das Ampelsystem kann man sofort sehen ob ein Build erfolgreich oder fehlgeschlagen war. Um Änderungen des Projekte zu dokumentieren und verfolgen wird jeder Änderung des Projektes in GitHub oder Eclipse mit relevanten Daten wie Name, Uhrzeit, Datum usw. dokumentiert.
Um Jenkins zu nutzen geben Sie in den Browser "**Ihr-IP-Adresse:8080**" (IP-Adresse des Ubuntu Servers: 141.28.73.53).

![](https://i.imgsafe.org/91b0a4cca9.png)

Mit "**Sign Up**" ein neue Benutzer anlegen, und auf "**New Item**" klicken und dann "**Freestyle Project**" auswählen.

![](https://i.imgsafe.org/923853d9b4.png)

Jetzt "**GiHub Project**" auswählen und die gefraghten Informationen eingeben.

![](https://i.imgsafe.org/92385c2950.png)

Runter scrollen und "**Git**" auswählen. Hier müssen sie auf "**Add**" das GitHub Accountname und Password eingeben und speichern.

![](https://i.imgsafe.org/9238657056.png)

Jetzt haben sie Ihre GitHub Repository mit Jenkins verbunden. Sie müssen anschiebend auf "**Build Now**" klicken um das Erste Build-version zu erstellen.

                                               
Damit ermöglicht Jenkins eine effektive **Änderungsmanagement**.

## Quellen

* Samuel Hille - "Software-Testumgebungen für Infomatiklabore" - Bachelorarbeit SPB WS 15/16
* https://github.com/
* https://jenkins.io/
* http://junit.org/junit4/
* https://maven.apache.org/
* https://eclipse.org/
                                                                          
_____________________________________________________________________________________________
_____________________________________________________________________________________________