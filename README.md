# KW Releases

Hier liegen die fertigen Programmpakete zum Herunterladen, für jedes Programm eigene Versionen.
Die Liste unten führt zum richtigen Download. Der Hinweis „Latest“ von GitHub hilft dabei nicht
weiter, er zeigt nur das zuletzt markierte Release, egal von welchem Programm.

| Programm | Was es ist | System | Download |
| :--- | :--- | :--- | :--- |
| [BGInfo-Reloaded](#bginfo-reloaded) | Schreibt Systeminfos auf den Desktop-Hintergrund, Ersatz für BGInfo | Windows 10, 11 und Server, 64 Bit | [Versionen `bginfo-reloaded-v…`](https://github.com/Kilowatt-W/kw-releases/releases?q=bginfo-reloaded&expanded=true) |
| [Desktop Garden](#desktop-garden) | Ordnet die Icons auf dem Desktop in Beeten | Windows 10 und 11, 64 Bit | [Versionen `garden-v…`](https://github.com/Kilowatt-W/kw-releases/releases?q=garden&expanded=true) |
| [openBOOX](#openboox) | Siehe [Projektseite](https://github.com/Kilowatt-W/openBOOX) | Android | [Versionen `openboox-v…`](https://github.com/Kilowatt-W/kw-releases/releases?q=openboox&expanded=true) |
| [Paste-as-Keys](#paste-as-keys) | Tippt die Zwischenablage in VMware- und VNC-Konsolen | Windows, 64 Bit | [Versionen `paste-as-keys-v…`](https://github.com/Kilowatt-W/kw-releases/releases?q=paste&expanded=true) |

<!-- Weiteres Programm: eine Zeile in der Tabelle und unten ein eigener Abschnitt nach dem Muster
der anderen. Jedes Programm bekommt einen eigenen Anfang für seine Tags, etwa `garden-v`. -->

### BGInfo-Reloaded

Eigenständiger, quelloffener Ersatz für Sysinternals BGInfo: schreibt Rechnername, IP, Betriebssystem,
Laufwerke und beliebige weitere Werte auf den Desktop-Hintergrund, mit grafischem Editor für die
Konfiguration. Quellcode, Anleitung und Versionshinweise im
[Projekt](https://github.com/Kilowatt-W/bginfo-reloaded).

Jedes Release bringt drei Dateien mit: `BGInfo-Reloaded.exe` (das Programm), `BGInfo-Reloaded-Editor.exe`
(der Editor) und `BGInfo-Reloaded.sample.json` (Beispielkonfiguration mit allen Optionen). Die exe sind
eigenständig, eine .NET-Installation ist nicht nötig. Die Releases entstehen automatisch aus dem
Release-Lauf des Projekts, ihre Tags beginnen mit `bginfo-reloaded-v`. Die Builds sind nicht signiert,
SmartScreen fragt deshalb nach.

#### Aktualisieren

Ab Version 2.33.0 holt sich das Programm neue Versionen von hier: von Hand mit
`BGInfo-Reloaded.exe --update` oder über den Knopf im Editor, automatisch mit `"update": { "auto": true }`
in der Konfiguration (höchstens alle 20 Stunden). Steht dort ein Update-Ordner (`update.path`), gilt
stattdessen dieser. Die Prüfsumme jeder Datei zeigt GitHub beim Release an; das Programm vergleicht sie
beim Herunterladen.
### openBOOX

Die signierten Android-APKs liegen unter [Releases](https://github.com/Kilowatt-W/kw-releases/releases). Ihre Tags beginnen mit openboox-v.

[Projekt und Einrichtung](https://github.com/Kilowatt-W/openBOOX) · [Bestätigte 0.2.23 herunterladen](https://github.com/Kilowatt-W/kw-releases/releases/tag/openboox-v0.2.23)

### Paste-as-Keys

Windows-Tool (x64), das die Zwischenablage als Tastenanschläge in VMware- und VNC-Konsolen tippt, wenn dort der Fokus liegt. Die Pakete (ZIP mit exe, ini und Anleitung, dazu SHA256) liegen unter [Releases](https://github.com/Kilowatt-W/kw-releases/releases). Ihre Tags beginnen mit paste-as-keys-v.

### Desktop Garden

Freier Desktop-Organizer für Windows: Icons in Beeten mit Lattenzaun, Ordner als Live-Ansicht, Tabs,
Regeln, mehrere Designs und 13 eingebaute Plugins. Layouts von Stardock Fences und Portals lassen
sich übernehmen. Ohne Konto und ohne Telemetrie.

**Voraussetzungen:** Windows 10 ab 1809 oder Windows 11 ab 22H2, 64 Bit. Die Einstellungen brauchen
die WebView2-Laufzeit von Microsoft Edge, die Windows 11 schon mitbringt.

#### Installieren

1. Bei den [Versionen von Desktop Garden](https://github.com/Kilowatt-W/kw-releases/releases?q=garden&expanded=true)
   das ZIP `desktop-garden-v<Version>-x64-portable.zip` herunterladen.
2. Ganz in einen leeren, beschreibbaren Ordner entpacken, nicht unter `C:\Program Files`.
3. `desktop-garden.exe` starten. Der Build ist nicht signiert, SmartScreen fragt deshalb nach.

Die Version ist portabel: Einstellungen und Protokolle liegen neben dem Programm, in `config` und
`Logs`, je PC in einem eigenen Unterordner. Beim Beenden über das Tray-Symbol erscheinen die
normalen Desktop-Icons wieder.

#### Plugins

Wie du die 13 Plugins hinzufügst und was sie können, steht mit Bildern in der
[Anleitung für die Plugins](desktop-garden/PLUGINS.md).

#### Aktualisieren

Ab Version 0.7.0 fragt das Programm einmal am Tag hier nach einer neuen Version und meldet sich,
wenn es eine gibt. Geladen und eingespielt wird sie erst auf Klick, Einstellungen und Beete bleiben.
Die Prüfung lässt sich in den Einstellungen unter „Info“ abschalten.

Von Hand geht es auch: das Programm über das Tray-Symbol beenden, das neue ZIP über den alten Ordner
entpacken und wieder starten.

#### Prüfsumme

Neben jedem ZIP liegt eine Datei `.zip.sha256`. In der PowerShell zeigt dieser Befehl die Prüfsumme
deines Downloads, sie muss mit der in der Datei übereinstimmen:

```powershell
Get-FileHash .\desktop-garden-v<Version>-x64-portable.zip -Algorithm SHA256
```

#### Lizenz

Apache License 2.0. Lizenztext, Hinweise und die Lizenzen der verwendeten Bibliotheken liegen im ZIP
(`LICENSE`, `NOTICE`, `THIRD-PARTY-LICENSES.txt`).

---

<sub>Desktop Garden ist ein Fork von [PecoFence](https://github.com/DayuanJiang/PecoFence) von Dayuan
Jiang und Mitwirkenden. Danke für die Vorarbeit!</sub>
