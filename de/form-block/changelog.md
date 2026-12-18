# Änderungsprotokoll für Form Block Pro

## Version 1.6.0 <Badge type="info" text="18. Dezember 2026" />

* Hinzugefügt: Statistiken unter **Werkzeuge > Formularübermittlungen**, die anzeigen, wie viele Formularanfragen erfolgreich waren, fehlgeschlagen sind oder vom Spamschutz abgelehnt wurden
* Hinzugefügt: Option, um die E-Mails zu Formularübermittlungen im Hintergrund zu versenden
* Hinzugefügt: Hochgeladene Dateien zu Formularen können nun in den Einstellungen gelöscht werden
* Hinzugefügt: Die Lizenz-Einstellungen zeigen nun an, ob die Lizenz auf dieser Website aktiv ist und wie viele Aktivierungen noch übrig sind
* Hinzugefügt: Hinweis im Backend, wenn keine Lizenzdaten eingegeben wurden, da ohne sie keine Aktualisierungen verfügbar sind
* Hinzugefügt: Unterstützung für den neuen Block für Radio-Button-Gruppen von Form Block in Abschnitten und Wiederholungsfeldern
* Verbessert: In einer Multisite müssen die Lizenzdaten nur noch einmal eingegeben werden und gelten dann für alle Websites
* Behoben: Formulare mit einem Datums-, Monats-, Wochen- oder Zahlenfeld innerhalb eines Wiederholungsfelds konnten beim Absenden fehlschlagen
* Behoben: Formulare konnten nicht abgesendet werden, wenn ein Pflichtfeld innerhalb eines Abschnitts oder Wiederholungsfelds durch eine Abhängigkeit ausgeblendet war
* Behoben: Alle hochgeladenen Dateien wurden abgelehnt, wenn in einem Formular nur eine der beiden maximalen Upload-Größen (insgesamt oder pro Datei) festgelegt war
* Behoben: Texte mit Zeilenumbrüchen konnten als zu lang abgelehnt werden, obwohl sie die erlaubte Länge eingehalten haben
* Behoben: Mehrere durch Komma getrennte E-Mail-Adressen wurden in E-Mail-Feldern abgelehnt, die mehrere Adressen erlauben
* Behoben: In einer Multisite blieben nach der Deinstallation des Plugins einige Lizenzdaten zurück
* Sicherheit: Über Links können nur noch Felder vorausgefüllt werden, für die das aktiviert wurde
* Sicherheit: Die Vorgaben eines Felds, beispielsweise ein Muster oder der minimale und maximale Wert, können nicht mehr durch manipulierte Übermittlungen umgangen werden
* Sicherheit: Abhängigkeiten von Feldern innerhalb von Abschnitten und Wiederholungsfeldern werden nun auch vom Server überprüft
* Sicherheit: Strengere Handhabung von individuellen Umleitungsseiten und individuellen Erfolgsmeldungen, um das Ausführen von Schadcode zu verhindern
* Sicherheit: In einer Multisite können nur noch Netzwerk-Administratoren die Lizenzdaten sehen und ändern
* Aktualisiert: PHP-Anforderung geändert von Mindestversion 7.4 auf 8.1

## Version 1.5.1 <Badge type="info" text="12. August 2026" />

* Verbessert: Wiederholungs-Elemente werden jetzt gruppiert und ihrem Löschen-Button zugeordnet
* Verbessert: Der dekorative Fortschrittsbalken in mehrstufigen Formularen ist nun für Screenreader ausgeblendet
* Verbessert: Der deaktivierte Zustand von nicht erreichbaren Formularschritten wird nun offengelegt
* Verbessert: Zustände in mehrstufigen Formularen sind jetzt auch über die Form und nicht mehr nur durch die Farbe unterscheidbar
* Verbessert: Der Fokus wird bei Schrittwechseln auf den Abschnitts-Container verschoben
* Verbessert: Überprüfungsfehler von Schritten werden nun ihren Feldern zugeordnet
* Behoben: Tastaturfalle und Modalität des Antwort-Dialogs
* Behoben: Das Steuerelement zum Hinzufügen von Wiederholungs-Elementen ist jetzt ein Button
* Behoben: Der Button zum Hinzufügen von Wiederholungs-Elementen wird deaktiviert, wenn das Maximum erreicht ist; das Maximum wird Screenreadern angekündigt und der Button nicht mehr komplett ausgeblendet
* Behoben: Fehleranzeige bei Mehrfachfeldern (z. B. das individuelle Datumsfeld) in Abschnitten
* Behoben: Einige kleinere Fehler bei den Wiederholungs-Elementen

## Version 1.5.0 <Badge type="info" text="27. Juli 2026" />

* Hinzugefügt: Abschnitte mit optionaler Fortschrittsanzeige
* Hinzugefügt: Minimale und Anzahl an Wiederholungen für Wiederholungsfelder
* Hinzugefügt: Löschen-Button für Wiederholungsfelder
* Verbessert: Abhängigkeits-Abschnitt wird ausgeblendet, wenn es kein Feld zur Auswahl gibt
* Verbessert: Fehlermeldung für ungültige Wiederholungsfelder
* Behoben: Handhabung von Abhängigkeiten während der Eingabe
* Behoben: Anzeige der Standard-Einwilligungsnachricht
* Behoben: Berechnung von Abhängigkeitsbedingungen
* Behoben: Registrierung von Textbereich-Attributen

## Version 1.4.1 <Badge type="info" text="23. März 2026" />

* Behoben: Handhabung von Abhängigkeiten mit Auswahlkästchen/Radio-Buttons, die individuelle Werte definiert hatten
* Behoben: Rahmen um den Schließen-Button im Antworten-Dialog unter WordPress 7.0 entfernt

## Version 1.4.0 <Badge type="info" text="20. September 2025" />

* Hinzugefügt: Auf lokal gespeicherte Formularübermittlungen kann nun direkt innerhalb von WordPress geantwortet werden
* Hinzugefügt: Unterstützung für die [Installation/Aktualisierung via Composer](/de/form-block/installation.md#installation-via-composer)
* Hinzugefügt: Die Fehlermeldung, die für ungültige Feldwerte angezeigt wird, ist nun anpassbar
* Verbessert: Assets für Funktionen (Abhängigkeiten, Drop-zone) werden nun nur geladen, wenn notwendig
* Verbessert: Registrierung der Blöcke ist nun schneller
* Behoben: Mehrere E-Mail-Adressen können nun auch durch Komma getrennt werden

## Version 1.3.0 <Badge type="info" text="29. März 2025" />

* Hinzugefügt: Wiederholungs-Block für Wiederholungsfelder
* Hinzugefügt: Feldwerte können nun optional via URL-Parameter ausgefüllt werden
* Hinzugefügt: Das Änderungsprotokoll wird dynamisch abgerufen
* Behoben: Das `size`\-Attribut wird nur noch angezeigt, wenn es verwendet werden darf
* Behoben: Verschiedene nicht kritische Probleme im Zusammenhang mit React

## Version 1.2.3 <Badge type="info" text="30. Dezember 2024" />

* Behoben: Potenzieller PHP-Fehler nach dem Abrufen der Lizenzinformationen

## Version 1.2.2 <Badge type="info" text="16. Dezember 2024" />

* Hinzugefügt: Unterstützung für From Block 1.5.0

## Version 1.2.1 <Badge type="info" text="4. November 2024" />

* Hinzugefügt: Unterstützung für WordPress 6.7
* Behoben: Der Download von lokalen Dateien hat manchmal versucht, die Dateien als Text anzuzeigen, statt sie herunterzuladen
* Behoben: Die Enter-Taste sendet bei vorhandener Drop-Zone nun auch das Formular ab, statt den Dialog zur Auswahl einer Datei anzuzeigen
* Behoben: Überprüfungsprobleme bei der Drop-Zone

## Version 1.2.0 <Badge type="info" text="2. September 2024" />

* Hinzugefügt: Option zum Hochladen von Dateien auf den Server, anstatt sie an die E-Mail anzuhängen, was normalerweise größere Uploads ermöglicht.
* Behoben: Die Drop-Zone wird jetzt korrekt für Datei-Eingabefelder registriert und kann jetzt im Backend ausgewählt werden.

## Version 1.1.4 <Badge type="info" text="17. Juni 2024" />

* Entfernt: Spezifische Eingabetypen, die nun auch in der kostenlosen Version verfügbar sind

## Version 1.1.3 <Badge type="info" text="9. Mai 2024" />

* Behoben: Potenzieller PHP-Fehler beim Speichern der Einstellungen
* Entfernt: Doppelte Kontrollelemente in der Seitenleiste bei einigen Feldern

## Version 1.1.2 <Badge type="info" text="4. Februar 2024" />

* Behoben: Potenzieller fataler Fehler nach einer Aktualisierung
* Behoben: PHP-Warnung durch fehlende Abhängkeitsdaten bei alten Formularen

## Version 1.1.1 <Badge type="info" text="29. Januar 2024" />

* Behoben: Erforderliche Felder wurden im Frontend beim Absenden nicht mehr überprüft
* Behoben: Fehlende deutsche Übersetzungen

## Version 1.1.0 <Badge type="info" text="29. Januar 2024" />

* Hinzugefügt: Unterstützung für Feldabhängigkeiten
* Hinzugefügt: Unterstützung für die Einstellung einer Aria-Beschreibung für jedes Feld
* Behoben: Fehlende Steuerelemente in Eingabefeldern der Pro-Version
* Hinweis: Diese Version erfordert mindestens WordPress 6.3

## Version 1.0.1 <Badge type="info" text="16. Oktober 2023" />

* Wir haben einen Fehler bei der automatischen Aktualisierung behoben.

## Version 1.0.0 <Badge type="info" text="2. Juli 2023" />

* Erste Veröffentlichung
