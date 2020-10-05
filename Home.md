
# Wochenberichtstool Benutzeranleitung

**Inhalt**

- [Einführung](#einführung)
- [Portabilität des Tools](#portabilität-des-tools)
  * [Linux-Umgebung](#linux-umgebung)
  * [Windows & Mac OS-Umgebung](#windows---mac-os-umgebung)
- [Software-Funktionen](#software-funktionen)
- [Die importierbaren Dateien](#die-importierbaren-dateien)
- [Jira](#jira)
  * [Export der CSV-Datei in Jira](#export-der-csv-datei-in-jira)
- [Bedienung des Tools](#bedienung-des-tools)
  * [Wie wird ein neues Projekt mit dem Tool erstellt?](#wie-wird-ein-neues-projekt-mit-dem-tool-erstellt-)
  * [Bedienung](#bedienung)
    + [Home Sheet](#home-sheet)
    + [Student Sheet](#student-sheet)
    + [Team Sheet](#team-sheet)
    + [Summary Sheet](#summary-sheet)
  * [Wichtig über das Tool zu wissen](#wichtig-über-das-tool-zu-wissen)
- [Tipps & Infos](#tipps---infos)

## Einführung

Das Wochenberichtstool wurde in Sommer 2020 in Rahmen des SWTP-Projekts entwickelt, damit Zeiterfassungen für Studierende effizient ausgeführt und ausgewertet werden können.
Das Tool liest eine bestimmte CSV-Datei ein und ordnet die Stunden, die eine Person gearbeitet hat, gruppiert nach Vorgängen und Komponenten jeder Person in ihr Blatt zu.
Es wurde mit der Skriptsprache VBA (Visual Basic Application) entwickelt.

## Portabilität des Tools

### Linux-Umgebung
Das Tool hat unter Linux mit LibreOffice die beste Leistung , weil es auf einem Linux-Rechner mit Hilfe der Software " **LibreOffice** "" programmiert worden ist.  

### Windows & Mac OS-Umgebung
Die Funktionalität des Tools ist hier gestört, weil diese Betriebssysteme " **Microsoft Office** " verwenden.
Die Software unterstützt aber VBA, der QuelleCode kann dann übertragen werden.
Jedoch muss das Frontend angepasst werden und die Buttons müssen mit ihrer entsprechenden FunKtion verbunden werden.

#### Anmerkungen
 - Um das Tool auf diese Betriebssysteme benutzen zu können, muss **LibreOffice** extra heruntergeladen werden.

## Software-Funktionen

 - Die Dateien werden wöchentlich importiert.
 - Das Tool stellt automatisch fest, ob bereits Daten importiert wurden oder nicht. Falls noch keine Daten importiert wurden, wird das Projekt initialisiert.
 - Die Personen Sheets (Blätter) werden automatisch erstellt.
 - Das Tool prüft bei einem Import immer die Namen der Personen, die aktuell an dem Projekt teilnehmen. Wenn ein neuer Name bzw. eine neue Benutzerkennung in der CSV Datei auftaucht (also eine neue Person sich dem Projekt anschließt), fügt das Tool automatisch die neue Person hinzu.
 - Die letzte importierte Woche kann gelöscht werden.
 - Eine oder mehrere Personen können gelöscht werden. Die gearbeiteten Stunden bleiben trotzdem im Projekt enthalten.
 - Das ganze Projekt kann gelöscht werden, indem man auf die Taste " **REFRESH** " drückt.


## Die importierbaren Dateien
Nur CSV-Dateien aus der Jira-Webanwendung können eingelesen werden. Das Tool ist dafür ausgelegt, Dateien, welche aus Jira exportiert wurden, einzulesen. Hier wurde die Zeiterfassung in Jira mithilfe der Erweiterung "Tempo" durchgeführt.

## Jira
### Export der CSV-Datei in Jira 
Zunächst muss in der oberen Leiste der Menüpunkt "Tempo" gewählt werden, um dann zu "Berichte" zu gelangen.

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/Berichte_Oeffnen.png)

Nun wird folgende Seite angezeigt. Hier kann nun ein neuer Bericht erstellt werden:

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/NeuenBerichtErstellen.png)

Beim Erstellen eines neuen Berichtes, muss ausgewählt werden nach welchen Parametern gruppiert werden soll. Hier wurde zuerst nach "Projekt", dann nach "Benutzer" und dann noch nach "Vorgänge" gruppiert.

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/BerichtParameter.png)

Es öffnet sich nun der Bericht mit der ausgewählten Gruppierung der Daten. Jetzt muss noch der Zeitraum eingestellt werden. Hier betrug der Zeitraum immer eine Woche. Der Start war ein Dienstag und das Ende der darauffolgende Montag.

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/BerichtErstellenScreen.png)

Es öffnen sich zwei Kalender, in denen die jeweiligen Datumsangaben ausgewählt werden können.

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/Zeitraum.png)

Nun müssen die gewählten Daten noch exportiert werden. Hierfür muss auf den Export Button geklickt werden. Als Format wird CSV gewählt.

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/Export.png)

## Bedienung des Tools

### Wie wird ein neues Projekt mit dem Tool erstellt?
Dies wird automatisch bei dem ersten Import der CSV-Datei gemacht. Zu Beginn existieren nur die Blätter "home", "Team" und "Summary". "Team" und "Summary" sind zunächst leer. Sobald die erste CSV-Datei importiert wurde, füllen sich diese beiden Blätter mit Daten und es werden Blätter für alle Personen, für die in der CSV Datei Arbeitsstunden enthalten sind, werden erzeugt.

### Bedienung
#### Home Sheet
Auf dem Home Sheet stehen für die verschiedenen Funktionen Buttons zur Verfügung. Mit "Update Sheets" kann eine neue CSV Datei, welche aus Jira exportiert wurde, importiert werden. Hierbei wird davon ausgegangen, dass die CSV Datei die Daten von einer Woche enthält. Die Wochennummerierung ist aufsteigend und beginnt bei 1. Mit jeder neu importierten CSV Datei wird eine Woche hinzugefügt.
Mit "Remove Last Week" können die Daten der letzten Woche wieder gelöscht werden. Dies ist nützlich, wenn beispielsweise aus Versehen die falsche CSV Datei importiert wurde.
Mit "Remove a Person's Sheet" kann das Blatt einer Person gelöscht werden.
Mit "Refresh" werden alle importierten Daten gelöscht. Alle Blätter von Personen werden gelöscht.

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/Start_Wochenbericht.png)


#### Student Sheet
Dieses Blatt enthält die Arbeitsstunden einer Person, unterteilt nach den Wochen. Je Woche werden die Gesamtarbeitsstunden, die Stunden je Komponente und die Stunden je Vorgang berechnet und dargestellt.

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/Student_Sheet.png)


#### Team Sheet
Hier werden die Arbeitsstunden des gesamten Teams für die jeweilige Woche dargestellt. Hier werden die Anzahl der Gesamtarbeitsstunden, die Stunden je Komponente und die Stunden je Vorgang berechnet und dargestellt.

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/Team_Sheet.png)

#### Summary Sheet
Hier werden die Arbeitsstunden, welche bereits insgesamt in dem Projekt gearbeitet wurden, dargestellt. Zum einen werden die Gesamtarbeitsstunden pro Person und pro Komponente angezeigt und zum anderen die Gesamtarbeitsstunden.

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/Summary_Sheet.png)




### Wichtig über das Tool zu wissen
- Die Blätter " **Team** ", " **home** " und " **Summary** " dürfen nicht gelöscht werden.
- Es dürfen keine weiteren Sheets (Blätter) erstellt werden außer die, die vom Tool erstellt worden.



## Tipps & Infos
 
- Wenn Sie sich den Quellcode ansehen möchten, kann die VBA-IDE (Integrierte Entwicklungsumgebung) mit der Taste-Kombination " **Alt + F11** " geöffnet werden.

- Das Wochenberichtstool kann unter diesem Link [Wochenberichtstool](https://github.com/kowalski2019/Weekly_report_tool) runtergeladen werden.
- LibreOffice ist herunterladbar unter diesem Link [LibreOffice](https://newdesign.libreoffice.org/download/libreoffice-stable/)

