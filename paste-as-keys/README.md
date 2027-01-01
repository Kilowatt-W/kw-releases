# Paste-as-Keys

Kleines Windows-Tool (x64), das den Text der Zwischenablage **als Tastenanschläge** in
VMware-Konsolen und VNC-Viewer tippt – für Konsolen ohne Clipboard-Sync (fehlende VMware Tools,
VNC ohne Clipboard-Channel, BIOS, Bootloader, Installer). Getippt wird nur, wenn ein
Ziel-Fenster den Fokus hat.

> **Status: Vorabversion.** Logik (Bereinigung, Zeichensatz-Umsetzung, Tastentabellen) ist per Test
> abgedeckt, der Praxistest gegen alle VMware-/VNC-Varianten steht noch aus. Darum wird die exe
> als *Pre-release* veröffentlicht.

## Download

Die exe liegt unter [Releases](https://github.com/Kilowatt-W/kw-releases/releases), die Tags beginnen mit
`paste-as-keys-v`. Jedes Release enthält `paste-as-keys.exe`, die Prüfsumme `paste-as-keys.exe.sha256`
und die Vorlage `paste-as-keys.ini`. Die exe wird vom Workflow
[`paste-as-keys-release`](../.github/workflows/paste-as-keys-release.yml) aus genau diesem Quellcode gebaut.

## Benutzung

1. `paste-as-keys.exe` starten – das Fenster zeigt die Zwischenablage als Klartext (Formatierung,
   unsichtbare Zeichen und Sonderleerzeichen sind entfernt). Der Text lässt sich bearbeiten.
2. Layout der VM (**Deutsch** / **Englisch US**) und Zeichensatz (**UTF-8** / **ISO-8859-1**) wählen.
3. **Tippen** (oder Strg+Enter) – das Fenster wird minimiert. Sobald ein VMware-/VNC-Fenster den
   Fokus hat (ggf. hineinklicken), wird getippt. **Esc** bricht ab.
4. Im Ziel-Fenster öffnet **Scroll Lock** das Fenster erneut. Ein zweiter Programmstart holt es ebenfalls nach vorn.
5. Beenden über den Button „Beenden“ (das X blendet das Fenster nur aus).

### Hinweise

- **ISO-8859-1** ersetzt Zeichen, die Latin-1 nicht kennt („ “ → `"`, – → `-`, € → `EUR`, … → `...`, Rest `?`).
  Den tatsächlichen Zeichensatz bestimmt die Locale der VM, getippt werden immer Tasten.
- Zeichen, die im gewählten Layout fehlen, gehen als Unicode-Ereignis raus – das ignorieren manche Konsolen.
- Die exe ist **unsigniert** und nutzt einen globalen Tastatur-Hook (nur für den Hotkey). Virenscanner und
  EDR können deshalb anschlagen. Quellcode und Build sind hier offen einsehbar.
- Bei verschluckten Zeichen in `paste-as-keys.ini` den Wert `delay` erhöhen.

## Konfiguration

Optional `paste-as-keys.ini` neben die exe legen (Vorlage im Release und in diesem Ordner):
Hotkey, Tippgeschwindigkeit, Start-Layout/-Zeichensatz, zusätzliche Ziel-Fenster (`match=…`).

## Build

Windows mit Go ≥ 1.24: `build.cmd`. Manuell:

```
go test ./...
go build -trimpath -ldflags "-H=windowsgui -s -w" -o paste-as-keys.exe .
```

Das Manifest (Common Controls v6, DPI) liegt als vorgebaute `rsrc_windows_*.syso` bei; neu erzeugen mit
`go-winres make`. Architektur, Entscheidungen und offene Punkte: [`CLAUDE.md`](CLAUDE.md).

## Release veröffentlichen

Entweder Tag `paste-as-keys-vX.Y.Z` pushen oder unter *Actions → paste-as-keys release → Run workflow* die Version
eintragen. Der Workflow baut, testet und legt das Release als Pre-release an (Token: Secret `RELEASE_TOKEN`,
ersatzweise der Standard-`GITHUB_TOKEN`).
