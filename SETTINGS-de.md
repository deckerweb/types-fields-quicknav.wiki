# Einstellungen und täglicher Einsatz

[Dokumentation](Home-de) · [English](SETTINGS)

## Erste Schritte

1. Einen unterstützten Provider und Types & Fields QuickNav aktivieren.
2. **Einstellungen → Types & Fields QuickNav** öffnen. Der Toolbar-Link heißt **QuickNav Einstellungen**.
3. Den passenden Einstellungs-Tab Provider und Navigation, Add-ons oder Allgemein öffnen. Vor dem Wechsel speichern; andere Bereiche bleiben erhalten.
4. Provider und einzelne Ziele auswählen und speichern.

Die Status-Blase „Aktiv“ beschreibt das erkannte Plugin. Die Verfügbarkeit beschreibt zugängliche Navigationsziele. Ein Plugin kann aktiv sein, ohne ein zugängliches Ziel bereitzustellen. Mögliche Gründe sind fehlende Module, fehlende Verwaltungsseiten oder unzureichende Berechtigungen. Gespeicherte Einstellungen bleiben erhalten, wenn ein Modul vorübergehend fehlt.

![Provider und Navigation in den Einstellungs-Tabs.](https://raw.githubusercontent.com/wiki/deckerweb/types-fields-quicknav/screenshots/settings-de.png)

Provider und Navigation in den Einstellungs-Tabs.

## Provider-Karten und Add-ons

Der Provider-Schalter steuert den jeweiligen Toolbar-Zweig. Unter „Menüpunkte“ lassen sich einzelne Ziele wählen. Nicht verfügbare Ziele erzeugen keine ungültigen Links.

Der eigene Add-on-Bereich zeigt den zugehörigen Provider und den Status jeder Erweiterung. Die ausgewählten ACF-Add-ons sind standardmäßig ausgeschaltet. Ihre Links setzen den Add-on-Schalter, den Provider-Schalter, einen aktiven kompatiblen Provider und ausreichende Berechtigungen voraus. Die Schalter aktivieren oder konfigurieren die Erweiterung selbst nicht.

![Add-ons und ihre Toolbar-Anzeige separat steuern.](https://raw.githubusercontent.com/wiki/deckerweb/types-fields-quicknav/screenshots/addons-de.png)

Add-ons und ihre Toolbar-Anzeige separat steuern.

## Allgemein

Die Frontend-Toolbar-Navigation ist standardmäßig ausgeschaltet. Ziele aus registrierten Admin-Menüs stehen im Verwaltungsbereich zur Verfügung; im Frontend erscheinen geprüfte Definitions-Inhaltstypen und optionale Inhaltslisten.

Inhaltslisten sind ein eigener, standardmäßig ausgeschalteter Bereich. Sie öffnen Inhalte registrierter eigener Inhaltstypen statt ihrer Provider-Definitionen. Interne Definitions-Inhaltstypen werden ausgeschlossen.

![Allgemeine Einstellungen für Toolbar, Inhaltslisten und Zugriff.](https://raw.githubusercontent.com/wiki/deckerweb/types-fields-quicknav/screenshots/general-de.png)

Allgemeine Einstellungen für Toolbar, Inhaltslisten und Zugriff.

## Rollen oder einzelne Benutzer ausschließen

Unter Allgemein Rollen auswählen und/oder exakte WordPress-Benutzernamen mit Komma oder Zeilenumbruch getrennt eingeben. Eine passende Rolle oder ein ausgewählter Benutzer blendet den gesamten QuickNav-Toolbar-Eintrag einschließlich Einstellungslink aus. Für Administratoren gibt es keine Ausnahme. Bei mehreren Rollen genügt eine ausgeschlossene Rolle.

Diese Sperren betreffen nur die Navigation dieses Plugins. Sie entziehen keine Provider-Berechtigungen und verbergen keine anderen WordPress-Menüs. Die Einstellungsseite bleibt für Konten mit `manage_options` erreichbar, damit sich Sperren korrigieren lassen. Unbekannte Benutzernamen erzeugen eine Fehlermeldung; die bisherige Benutzerauswahl bleibt erhalten. In Multisite gelten Einstellungen und Sperren je Website.

## Deinstallation

Standardmäßig bleiben Einstellungen erhalten. Wer die QuickNav-Option dieser Website löschen möchte, aktiviert vor der Deinstallation die ausdrückliche Löschoption. Provider-Daten und Inhalte werden niemals gelöscht. Für gemeinsame Daten der deckerweb Library gelten deren eigene Einstellungen.

## Einstellungen in übersichtlichen Tabs

Wechsle zwischen Provider und Navigation, Add-ons und Allgemein. Jeder Tab hat eine eigene URL und funktioniert ohne JavaScript; nur der gerade gespeicherte Bereich wird geändert.

## Toolbar-Icons

Lokale Lucide-Icons kennzeichnen das Hauptmenü, Provider, Inhaltslisten und QuickNav-Einstellungen. Die Textbeschriftungen bleiben vollständig erhalten; die Symbole sind dekorativ.

## Komfort und Ressourcen

Unter **Allgemein** trennen Karten Toolbar-Anzeige, Inhaltslisten, Rollen-/Benutzersperren und Daten. Für das Haupt-Icon stehen 20 lokale Lucide-Symbole bereit; die Provider verwenden unterschiedliche Layout-Symbole. Der Hauptpunkt hat genau einmal 6 px Abstand zum Text.

**Ressourcen-Links für Integrationen anzeigen** ist zunächst aus. Eingeschaltet erscheinen offizielle Dokumentation, gesonderte Entwickler-Referenzen und verifizierte YouTube-Kanäle, soweit vorhanden, pro Integration in einer nativen abgesetzten Toolbar-Gruppe. Links öffnen mit Hinweis in einem neuen Tab. Ohne eigenständige Dokumentation dient die WordPress.org-Plugin-Seite als Rückfallziel. Ressourcen folgen Provider-, Add-on- und Berechtigungsregeln; sie erzeugen keinen eigenständigen leeren Provider-Zweig. Das Plugin lädt keine externen Dokumente oder Videos vorab.

Bei **Inhaltslisten** gilt: Häkchen = anzeigen. Erst die Funktion einschalten, dann gewünschte Listen auswählen. Alte Ausblendungen werden übernommen. Nach dem Speichern bleiben neue Inhaltstypen zunächst abgewählt; Auswahlen für vorübergehend inaktive Inhaltstypen bleiben gespeichert. Filter und „Angezeigte auswählen/abwählen“ betreffen nur sichtbare Treffer. Ohne JavaScript funktionieren die einzelnen Häkchen weiterhin.

Ausgeschaltete Hauptschalter erhalten Unterauswahlen. Die dezente Hinterlegung kennzeichnet die ruhenden Einstellungen; sie bleiben bearbeitbar. Provider-Zähler trennen verfügbare ausgewählte Ziele von gespeicherten, derzeit nicht verfügbaren Auswahlen. Add-ons werden separat behandelt. Nur nachweisbare Berechtigungsfehler heißen „Keine Berechtigung“; bei nicht registrierten Menüs bleibt die Ursache bewusst offen.

Ein Tabwechsel mit ungespeicherten Änderungen fragt nach. Beim Schließen/Neuladen verwendet der Browser seine eigene Warnung; deren Wortlaut und Anzeige hängen vom Browser ab. Beim Speichern erscheint keine solche Warnung. Ohne JavaScript bitte vor jedem Wechsel speichern.

## Eigene Hauptbeschriftung

Unter Allgemein → Toolbar-Anzeige lässt sich die Beschriftung des Hauptpunkts pro Website ändern. Das Feld leer lassen und speichern, um die übersetzte Standardbeschriftung wiederherzustellen. Die Auswahl des Haupt-Icons bleibt davon unabhängig.
