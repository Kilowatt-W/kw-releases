# Paste-as-Keys – Projektkontext für Claude Code

Ton: knapp, technisch präzise, gern trocken-ironisch, aber substanziell.

## Zweck
Kleines Windows-Tool, das den Text der Zwischenablage **als Tastenanschläge (Scancodes)** in
VMware-Konsolen und VNC-Viewer tippt – für Konsolen ohne Clipboard-Sync (VMware Tools fehlen,
VNC ohne Clipboard-Channel, BIOS/Bootloader/Installer). Getippt wird nur, wenn ein Ziel-Fenster
den Fokus hat.

## Stand (v1.1, 2026-12-18)
- Reines Go, **keine externen Abhängigkeiten**, nur `syscall` auf user32/kernel32/gdi32. Eine einzige exe.
- Läuft **resident** im Hintergrund, Fenster per Hotkey (Standard: Scroll Lock im Ziel-Fenster).
- Editor-Fenster (Win32, ohne GUI-Bibliothek): Zwischenablage als Klartext, editierbar;
  Radios Layout DE/US und Zeichensatz UTF-8/ISO-8859-1; Checkbox „abschließende Zeilenumbrüche entfernen".
- „Tippen"/Strg+Enter → Fenster minimiert → Tool wartet (max. 60 s), bis ein Ziel-Fenster den Fokus hat → tippt. Esc bricht ab.
- Zweiter Programmstart holt das Fenster der laufenden Instanz nach vorn (Mutex + Event). X-Button minimiert nur, Beenden per Button.
- Konfiguration optional in `paste-as-keys.ini` neben der exe (Hotkey, delay, layout, encoding, trim, editor, showonstart, match=…).
- **Wichtig: GUI und Tippen sind nie auf echtem Windows/VMware gelaufen.** Entwickelt per Cross-Compile
  unter Linux. Getestet ist nur die plattformunabhängige Logik (`go test`). Erster echter Test steht aus.

## Dateien
| Datei | Inhalt |
|---|---|
| `main.go` | Einstieg, Low-Level-Tastatur-Hook (Hotkey), Single-Instance, Message-Loop (Strg+Enter, Strg+A) |
| `gui.go` | Fenster, Controls, Layout (DPI-skaliert), `wndProc`, Zwischenablage→Editor, `startSend` |
| `typing.go` | `typeFlow` (auf Fokus warten, tippen, Esc-Abbruch), `pressStep`, Ziel-Fenster-Erkennung (`allowed`) |
| `winapi.go` | alle DLL-Procs, `SendInput`-Wrapper, Clipboard (CF_UNICODETEXT), Vordergrundfenster, Hilfsfunktionen |
| `text.go` | **plattformunabhängig**: `cleanText`, `toLatin1`, DE/US-Tastentabellen, `planText` (Text → Tastenplan) |
| `config.go` | **plattformunabhängig**: `options`, `config`, ini-Parser, Hotkey-Parser |
| `text_test.go` | Unit-Tests (laufen auf jedem OS: `go test ./...`) |
| `winres/winres.json` + `rsrc_windows_*.syso` | Manifest (Common Controls v6, DPI „system"), Versionsinfo; erzeugt mit `go-winres make` |
| `build.cmd` | Build unter Windows |

## Build
Windows: `build.cmd` (installiert bei Bedarf `go-winres`, erzeugt `.syso`, testet, baut).
Manuell: `go-winres make` → `go build -trimpath -ldflags "-H=windowsgui -s -w" -o paste-as-keys.exe .`
Cross-Compile unter Linux/macOS: zusätzlich `GOOS=windows GOARCH=amd64 CGO_ENABLED=0`.
Die `.syso`-Dateien liegen bewusst im Repo, damit `go build` auch ohne `go-winres` das Manifest einbindet.
Hinweis: `go vet` meldet 3× „possible misuse of unsafe.Pointer" (Win32-Zeiger) – bekannt, harmlos.

## Architektur-Eckpunkte
- **Ein UI-Thread** (`runtime.LockOSThread` in `main`) besitzt Fenster, Hook und Message-Loop. Hook-Callback muss schnell
  sein (LL-Hook-Timeout) → macht nur `PostMessage(wmShowEditor)` bzw. `go directPaste()`.
- Tippen läuft in einer Goroutine (`typeFlow`), Statusanzeige per `SetWindowText` von dort (SendMessage über Thread-Grenzen, UI-Thread pumpt).
- Eigene Eingaben (`SendInput`) tragen `LLKHF_INJECTED` und werden im Hook ignoriert.
- Zwischenablage wird nur neu geladen, wenn sich `GetClipboardSequenceNumber` geändert hat (Bearbeitung im Fenster bleibt erhalten); Button „neu laden" erzwingt.

## Entscheidungen (und warum)
- **Scancodes statt Unicode-Events:** VMware/VNC ignorieren `KEYEVENTF_UNICODE` meist. Unicode nur als Fallback für Zeichen, die im Layout fehlen.
- **Eigene Layout-Tabellen (DE, US) statt `LoadKeyboardLayout`/`VkKeyScanEx`:** unabhängig vom Host-Layout, keine Nebenwirkung auf die Sprachleiste des Users.
  Gewählt wird das Layout **im Gast**. DE: AltGr = RAlt (E0 38), tote Tasten `^ ´ `` bekommen ein Leerzeichen, Akzentbuchstaben (é è â …) über tote Taste + Basis.
- **Hotkey Scroll Lock (nicht Strg+Alt+…):** Strg+Alt ist in VMware Workstation der Cursor-Release; Strg+Shift schaltet in Windows-Gästen das Layout um.
  Per ini änderbar (`hotkey=ctrl+shift+f12`).
- **„ISO-8859-1" bedeutet Zeichenreduktion, keine Byte-Kodierung:** Getippt werden Tasten, den Zeichensatz bestimmt die Locale der VM.
  ISO ersetzt Nicht-Latin-1-Zeichen („ “ → `"`, – → `-`, € → `EUR`, … → `...`, Rest `?`).
- **Klartext:** gelesen wird nur `CF_UNICODETEXT`; zusätzlich `cleanText` (Zero-Width, Soft-Hyphen, BOM, NBSP→Space, Steuerzeichen raus, Zeilenenden vereinheitlicht).
- **Zielerkennung:** Prozessname (Glob, z. B. `vncviewer*.exe`) oder Titelteil (`vmware`, `vnc`, `novnc`); `match=*` = überall. Das eigene Fenster ist nie Ziel.
- **Zweiter Start = Fenster zeigen** (nicht beenden), Beenden nur über Button/Task-Manager.

## Bekannte Schwächen / Ideen (Backlog)
1. **Echter Praxistest** mit VMware Workstation, VMRC, VNC-Viewern (RealVNC, TightVNC, TigerVNC), noVNC im Browser; `delay` ggf. anpassen.
2. Status (wartet / tippt / fertig) ist nur im Taskleisten-Tooltip sichtbar → kleines Overlay oder Tray-Icon mit Menü (Beenden, Fenster zeigen).
3. Weitere Layouts (CH-DE, UK, FR) – Tabellen in `text.go` sind klein und leicht erweiterbar.
4. Auswahl (Layout/Zeichensatz) wird nicht persistiert (nur Startwerte aus der ini).
5. Unsigniert + globaler Tastatur-Hook → Defender/EDR kann anschlagen. Ggf. signieren oder Ausnahme eintragen.
6. Benutzer tippt während des Tippens → wird nicht blockiert (Esc bricht ab). Optional `BlockInput` (braucht Admin) oder Warnhinweis.
7. Sehr lange Texte: kein Fortschrittsanzeiger.

## Entstehung
Anfrage: „Kleines Copy-and-Paste-Tool, das Text auch in VMware-Konsole/VNC einfügen kann – nur tippen, wenn der Fokus im Konsolenfenster ist."
Stufen: (1) AutoHotkey-v2-Skript → (2) Go-exe mit Hook + Scroll Lock → (3) v1.1: Editor-Fenster, Klartext-Bereinigung,
Layout DE/EN, UTF-8/ISO. Entwicklungsumgebung war ein Linux-Container (Cross-Compile), daher Punkt 1 im Backlog.
