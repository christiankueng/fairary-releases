# Fairary für Windows

**Vergleiche deinen Lohn mit Schweizer Lohndaten.** Prüfe ein Stellenangebot, vergleiche Fixlohn und Gesamtlohn oder schätze ab, wie sich ein anderes Pensum und die Teuerung auswirken.

Die Lupe bei der Berufswahl findet 40’881 deutsche Berufsbezeichnungen aus 38 Berufsgruppen. Wähle bei mehreren Zuordnungen die passende Berufsart nach deinen Aufgaben. Für 76 Branchen kannst du einen eigenen Vergleich einblenden. Stundenlohn, Schichtzulagen und Provisionen lassen sich bei Vertrag und Angebot getrennt eingeben. Für Vergleiche mit einem GAV oder einer Lohnklasse kannst du eigene Werte im Lohnband hinterlegen.

## Download und Start

**[Fairary 0.12.5 · Beta für Windows x64](https://github.com/christiankueng/fairary-releases/releases/tag/v0.12.5)**

[Fairary.exe herunterladen](https://github.com/christiankueng/fairary-releases/releases/download/v0.12.5/Fairary.exe) · [ZIP mit Start.txt herunterladen](https://github.com/christiankueng/fairary-releases/releases/download/v0.12.5/Fairary-Windows-0.12.5.zip)

- **Fairary.exe** kannst du direkt in einem eigenen, beschreibbaren Ordner speichern und per Doppelklick starten.
- **Das ZIP** ist kleiner und enthält dieselbe EXE sowie die Anleitung `Start.txt`. Entpacke das ZIP in einen eigenen, beschreibbaren Ordner und öffne `Fairary.exe`.

Sichere vor einem Wechsel deine Eingaben und beende die bisherige Version. Die EXE hat keine Windows-Codesignatur. Windows kann beim ersten Start vor einem unbekannten Herausgeber warnen.

Fairary öffnet ein eigenes Fenster. Unter Windows 11 folgen die Titelleiste und der Rahmen deiner Farbwahl in Fairary. Wenn die Microsoft-WebView2-Laufzeit fehlt, öffnet sich die Oberfläche im Standardbrowser. In diesem Fall muss das kleine Fairary-Fenster während der Arbeit offen bleiben. Schliesse es zum Beenden der Anwendung.

## Deine Daten

Die Lohnanalyse läuft lokal. Die eingebauten Vergleiche funktionieren offline. Deine Angaben bleiben zunächst im Arbeitsspeicher. Über das Symbol rechts neben **Profil** kannst du die lokale Speicherung aktivieren oder eine Sicherung exportieren. Der Schild mit Haken bestätigt die automatische Speicherung auf deinem Gerät. Fairary verwendet dafür ausschliesslich verschlüsselte `.fairary`-Dateien mit Passwort. Alte JSON-Profile lassen sich nicht mehr öffnen. Bewahre Passwort und Sicherung sorgfältig auf.

Die Datei enthält auch die ausgewählten Berufsbezeichnungen und deine übernommenen Vergleichswerte von Salarium, Robert Half, SGB und SECO. Für Sicherungen mit Berufsbezeichnungen aus dem neuen Verzeichnis benötigst du mindestens Version 0.12.2. Beim Entsperren oder Importieren kannst du die Werte offline ansehen. Fairary speichert keine Zustimmung zu einer Salarium-Abfrage und ruft die Werte beim Öffnen nicht erneut ab.

Ab Version 0.12.3 speichert Fairary auch die Szenarioauswahl und die Rechnung zum übernommenen Zieljahreslohn. Frühere Dateien bleiben lesbar. Sie enthalten keine Angaben zur damaligen Zielauswahl. Für Sicherungen mit diesen neuen Angaben, einer eigenen Lohnart bei Robert Half oder einem genauen Umrechnungsverhältnis des Bonus benötigst du mindestens Version 0.12.3.

Für eine freiwillige Salarium-Abfrage werden erst nach deiner Bestätigung die angezeigten Merkmale an das Bundesamt für Statistik übermittelt. Ein Klick auf externe Quellen öffnet die jeweilige Website. Beim Download oder einer Update-Prüfung erhält GitHub Verbindungsdaten wie die IP-Adresse. Fairary sendet dabei keine Lohn- oder Profildaten an GitHub.

Das eigene Fenster nutzt die installierte Microsoft Edge WebView2 Runtime. Microsoft Defender SmartScreen übermittelt Informationen zur Sicherheitsprüfung an Microsoft. WebView2 erfasst erforderliche und je nach Windows-Einstellungen optionale Diagnosedaten. Bei einem Absturz können Speicherabbilder an Microsoft gesendet werden. [Datenschutz bei WebView2](https://learn.microsoft.com/de-de/microsoft-edge/webview2/concepts/data-privacy) · [Microsoft-Datenschutzerklärung](https://aka.ms/privacy)

## Drucken und PDF

Klicke auf das Druckersymbol oder drücke Strg+P. In der Vorschau kannst du Grafiken, Tabellen und Texte aus mehreren Unterseiten auswählen und ihre Reihenfolge ändern. Quellen ergänzt du einzeln per Häkchen. Prüfe vor der Ausgabe, welche Angaben auf den A4-Seiten stehen.

Lege unter «Dokumentstandard» Hoch- oder Querformat fest. Für einzelne Seiten kannst du die Ausrichtung direkt in der Vorschau oder in der «Seitenübersicht» ändern. Mit «Wie Dokument» folgt die Seite wieder dem Standard.

Mit «Als PDF speichern» wählst du im Windows-Fenster den Speicherort. Im Browser wählst du im Druckdialog ein PDF-Ziel. Die PDF-Datei kann persönliche Angaben und Lohnbeträge enthalten und ist unverschlüsselt.

## Updates

Klicke unten auf die Versionsnummer. Dort kannst du nach Updates suchen und die Prüfung beim Start einschalten. Eine neue Ausgabe wird erst nach Bestätigung installiert. Sichere zuvor deine Eingaben. Nach einem Neustart musst du den verschlüsselten Arbeitsstand erneut entsperren.

## Hinweise zur Beta

Die Vergleiche dienen der Orientierung. Bitte prüfe wichtige Ergebnisse anhand der unter **Quellen** aufgeführten Datenstände. Melde Fehler mit fiktiven Beispielen. Stelle keine Löhne, Profile, Passwörter oder Screenshots mit persönlichen Angaben in öffentliche Fehlermeldungen.

Herausgegeben von Christian Küng. [Lizenz für die persönliche Nutzung](https://github.com/christiankueng/fairary-releases/blob/main/LICENSE.md). Für Drittsoftware und Vergleichsdaten gelten die jeweils angegebenen Bedingungen.
