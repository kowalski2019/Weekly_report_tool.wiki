
<center> **Wochenberichtstool Benutzeranleitung** </center>

# Einführung

Das Wochenberichtstool wurde in Sommer 2020 in Rahmen des SWTP-Projekts entwickelt, damit Zeiterfassungen pro Studenten effizient aufgeteilt werden.
Das Tool liest eine bestimmte CSV-Datei ein und ordnet die Stunden,Vorgänge und Komponente jeder Person jeweils in ihr Blatt zu.
Es wurde mit der Skriptsprache VBA (Visual Basic Application) entwickelt.

# Portabilität des Tools

    ## Linux-Umgebung
     Das Tool hat auf diesem System die besten Leistungen mit LibreOffice, weil es auf
     einem Linux-Rechner mit hilfe des Software " **LibreOffice** "" bis zum Fuß programmiert worden.  

    ## Windows & Mac OS-Umgebung
    Die funktionalität des Tools hier gestört, weil diese Betriebssysteme " **Microsoft Office** " verwendet.
    Das Software unterstützt zwar VBA
    Der QuelleCode kann uebertragen werden.
    muss aber das Frontend angepasst werden un jeweils eine Taste an ihre entsprechende Function verbunden werden.

    * Anmerkungen: Die Mac OS Rechner können im Prinzip das Tool problemlos ausführen, weil das System zu Unix-Betriebssysteme
                   gehört. Dafür wird das Software " **LibreOffice** " verwendet. 


# Die lesbaren Dateien
Nur CSV-Dateien aus der Jira-Webanwendung sind zugelassen. Das Tool ist dafür ausgelegt Dateien, welche aus Jira exportiert wurden, einzulesen. Hier wurde die Zeiterfassung in Jira mit Hilfe der Erweiterung "Tempo" durchgeführt.

# Jira
## Export der CSV-Datei in Jira 
Zunächst muss in der oberen Leiste der Menüpunkt "Tempo" gewählt werden, um dann zu "Berichte" zu gelangen.

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/Berichte_Oeffnen.png)

Nun wird folgende Seite angezeigt. Hier kann nun ein neuer Bericht erstellt werden:

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/NeuenBerichtErstellen.png)

Beim Erstellen eines neuen Berichtes muss ausgeählt werden nach welchen Parametern gruppiert werden soll. Hier wurde zuerst nach "Projekt", dann nach "Benutzer" und dann noch nach "Vorgänge" gruppiert.

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/BerichtParameter.png)

Es öffnet sich nun der Bericht mit der ausgewählten Gruppierung der Daten. Jetzt muss noch der Zeitraum eingestellt werden. Hier betrug der Zeitraum immer eine Woche. Der Start war ein Dienstag und das Ende der darauffolgende Montag.

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/BerichtErstellenScreen.png)

Es öffnen sich zwei Kalender, in denen die jeweiligen Datumsangaben ausgewählt werden können.

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/Zeitraum.png)

Nun müssen die gewählten Daten noch exportiert werden. Hierfür muss auf den Export Button geklickt werden. Als Format wird CSV gewählt.

![](https://raw.githubusercontent.com/kowalski2019/Weekly_report_tool/master/Doku/Export.png)

## Das Aussehen der Datei

# Wie wird ein neues Projekt mit dem Tool erstellt?
    Dies wird automatisch bei dem ersten Import der CSV-Datei gemacht.

# Wichtig über das Tool zu wissen
    - Die Blätter " **Team** ", " **home** " und " **Summary** " dürfen nicht gelöscht werden.
    - Es darf keine weitere Sheets(Blätters) erstellt werden außer die, die vom Tool erstellt worden.

# Software-Funktionen

 - Die Datein werden Wochentlich importiert.
 - Das Tool merkt sich die Eröffnung der CSV-Datein bzw: ob es ein ertes Import.</br>
    dadurch weißt es, ob es ein neues Projekt ist oder nicht. 
 - Die Personen Sheets( Blätters) werden automatisch erstellt.
 - Es Prüft immer bei einem Import die Namen der Personen, die aktuel an das projekt teilnehmen und wenn eine neue Person in der CSV datei ist (heißt eine neue Person tretet das Projekt bei), fügt dann das Tool automatish die neue Person hinzu.
 - Die letzte importierte Woche kann gelöscht werden.
 - eine Person oder mehere Personen können gelöscht werden,</br>seine(ihre) gearbeite Stunden bleiben Trotzdem im Projekt fest.
 - Das ganze Projekt kann gelöscht werden, indem man auf die Taste " **REFRESH** " drückt.

 # Tipps & Infos
 
    - Wenn Sie sich der QuelleCode ansehen möchte, kann das VBA-IDE(Integrierte Entwicklungsumgebung) mit dieser Taste-Kombination
     " **Alt + F11** " aufgemacht werden.

    - Das Wochenberichtstool kann unter diesem Link [Wochenberichtstool](https://github.com/kowalski2019/Weekly_report_tool) runtergeladen werden.

