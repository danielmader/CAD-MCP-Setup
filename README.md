# MCP-Server für FreeCAD und KiCad in Claude Code

Diese Anleitung richtet zwei MCP-Server ein. Danach kann Claude Code FreeCAD und
KiCad direkt bedienen: Modelle anlegen, Boards lesen und bearbeiten, ERC/DRC
ausführen, Fertigungsdaten exportieren.

Sie gilt für **Windows** und **Linux** (native Pakete und Flatpak). Sie ist so
geschrieben, dass ein Mensch sie Schritt für Schritt abarbeiten kann. Ein
Coding-Agent kann sie ebenfalls ausführen; die Prüfschritte am Ende jedes
Abschnitts zeigen, ob alles funktioniert.

| | FreeCAD | KiCad |
|---|---|---|
| Server | [neka-nat/freecad-mcp](https://github.com/neka-nat/freecad-mcp) (MIT) | [skfine24/KiCad_MCP](https://github.com/skfine24/KiCad_MCP), Commit `69ab32c` (MIT, siehe [B0](#b0-welche-version)) |
| Getestete Version | 0.1.33 mit FreeCAD 1.1 und 26.3 (Flatpak) | 0.9.13, Commit `69ab32c`, mit KiCad 10.0.8 unter Linux (Flatpak) |
| Verbindung | Addon in FreeCAD startet einen RPC-Server auf `127.0.0.1:9875` | IPC-API von KiCad (Socket) und `kicad-cli` |
| Muss die GUI laufen? | Ja, mit gestartetem RPC-Server | Nur für die Live-Tools; Datei-Tools laufen ohne GUI |

> **Hinweis für Agents:** Alle Befehle sind nicht-interaktiv. Pfade mit
> `USER` bzw. `%USERPROFILE%` durch die echten Werte ersetzen. Vor dem
> Bearbeiten von `~/.claude.json` eine Sicherung anlegen. Schritte, die nur
> in der GUI gehen, sind mit **(GUI)** markiert; die muss der Mensch erledigen.

---

## Voraussetzungen (beide Systeme)

- **Claude Code** (CLI oder VS-Code-Extension).
- **uv** (bringt `uvx` mit): <https://docs.astral.sh/uv/getting-started/installation/>
  - Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`
  - Windows (PowerShell): `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
- **git**, nur für den FreeCAD-Addon-Download.
- FreeCAD **26.3** oder **1.1** und/oder KiCad **10.0.x**.

### Wo die Server eingetragen werden

Die Server werden **user-weit** registriert, damit sie in jedem Projekt
verfügbar sind. Mit dem `claude`-CLI:

```sh
claude mcp add --scope user <name> [--env KEY=VALUE ...] -- <befehl> <argumente...>
claude mcp list        # prüfen
```

Wer nur die VS-Code-Extension hat (kein `claude` im PATH), trägt den Server von
Hand in `~/.claude.json` (Windows: `%USERPROFILE%\.claude.json`) ein, im
obersten Objekt unter `"mcpServers"`. Die JSON-Beispiele unten zeigen genau
diesen Eintrag.

Nach jeder Änderung **Claude Code neu starten**. In VS Code reicht ein neuer
Chat oder „Developer: Reload Window“.

---

## Teil A: FreeCAD

### A1. Addon installieren

```sh
git clone https://github.com/neka-nat/freecad-mcp.git
```

Den Ordner `addon/FreeCADMCP` in das `Mod`-Verzeichnis von FreeCAD kopieren
oder verlinken. Danach muss dort `Mod/FreeCADMCP/InitGui.py` liegen, ohne
zusätzliche Ordnerebene.

FreeCAD legt die Benutzerdaten in einem Versionsordner ab, zum Beispiel `v26-3`
oder `v1-1`. Es nimmt den neuesten Versionsordner, der schon existiert. Gibt es
noch keinen, legt es einen für die eigene Version an. Das heißt:

- Frische Installation von FreeCAD 26.3: Ordner `v26-3`.
- FreeCAD 26.3 als Update von 1.1: FreeCAD nutzt weiter `v1-1`, solange es keinen
  neueren Versionsordner gibt. Das bereits installierte Addon bleibt also aktiv.

| Installation | `Mod`-Verzeichnis |
|---|---|
| Windows | `%APPDATA%\FreeCAD\<Versionsordner>\Mod\` |
| Linux, Flatpak | `~/.var/app/org.freecad.FreeCAD/data/FreeCAD/<Versionsordner>/Mod/` |
| Linux, Distribution | `~/.local/share/FreeCAD/<Versionsordner>/Mod/` |
| Linux, Ubuntu (älter) | `~/.FreeCAD/Mod/` |

Den Pfad, den deine Installation wirklich nutzt, zeigt FreeCAD selbst: In
FreeCAD **Ansicht → Paneele → Python-Konsole** öffnen und das ausführen:

```python
import os; print(os.path.join(FreeCAD.getUserAppDataDir(), "Mod"))
```

Beispiele für eine frische Installation von FreeCAD 26.3. Bei einem Update von 1.1
`v26-3` durch `v1-1` ersetzen:

```powershell
# Windows (PowerShell), im geklonten Repo
Copy-Item -Recurse addon\FreeCADMCP "$env:APPDATA\FreeCAD\v26-3\Mod\"
```

```sh
# Linux Flatpak; ein Symlink hält das Addon beim git pull aktuell
mkdir -p ~/.var/app/org.freecad.FreeCAD/data/FreeCAD/v26-3/Mod
ln -s "$PWD/addon/FreeCADMCP" ~/.var/app/org.freecad.FreeCAD/data/FreeCAD/v26-3/Mod/
```

### A2. RPC-Server in FreeCAD starten (GUI)

1. FreeCAD neu starten.
2. Arbeitsbereich **MCP Addon** wählen.
3. In der Werkzeugleiste **Start RPC Server** klicken. Die Statusleiste meldet
   `127.0.0.1:9875`.
4. Empfohlen: Menü **FreeCAD MCP → Auto-Start Server** anhaken. Dann startet
   der Server bei jedem FreeCAD-Start automatisch.

Das Flatpak braucht keine Zusatzrechte. Es hat Netzwerkzugriff, und der Host
erreicht `127.0.0.1:9875` direkt.

### A3. MCP-Server registrieren

Die Version des Servers sollte zur Addon-Version passen. Sie steht in
`addon/FreeCADMCP/package.xml` unter `<version>`.

```sh
claude mcp add --scope user freecad -- uvx freecad-mcp@0.1.33
```

Oder als JSON in `~/.claude.json` → `mcpServers`:

```json
"freecad": {
  "type": "stdio",
  "command": "uvx",
  "args": ["freecad-mcp@0.1.33"]
}
```

### A4. Prüfen

1. RPC-Port prüfen:
   - Linux: `ss -ltn | grep 9875`
   - Windows: `Get-NetTCPConnection -LocalPort 9875 -State Listen`
2. Claude Code neu starten und fragen: *„Liste die offenen FreeCAD-Dokumente
   auf.“* Das Tool `list_documents` muss eine Liste liefern, z. B. `["Unnamed"]`.

---

## Teil B: KiCad

### B0. Welche Version

Wir nutzen das Original [skfine24/KiCad_MCP](https://github.com/skfine24/KiCad_MCP),
und zwar den Commit `69ab32c` auf `main`. Erst ab diesem Commit läuft der
Server unter Linux. Der Pull Request
[skfine24/KiCad_MCP#4](https://github.com/skfine24/KiCad_MCP/pull/4) hat am
2026-12-12 diese Änderungen übernommen:

- Umgebungsvariablen für KiCads Python (`KICAD_PYTHON`), `pcbnew` (`KICAD_PCBNEW`)
  und die 3D-Modelle (`KICAD10_3DMODEL_DIR`).
- 3D-Modelle wie in KiCad: fehlt eine `.wrl`, nimmt der Server die `.step`
  daneben und umgekehrt. Im Flatpak findet die Kollisionsprüfung die Modelle.
- Projektbibliotheken: `sch_add_symbol` und `get_pinout` lesen die
  `sym-lib-table` des Projekts.
- Richtiger Projektname beim ersten Symbol in einem leeren Schaltplan. Sonst
  zeigt KiCad „?“ statt der Referenzen.
- `KICAD_MCP_NETLIST_DIR`: der Netzlisten-Cache landet außerhalb des
  Projektordners.

Noch kein Release-Tag enthält diese Änderungen. Deshalb steht in den Befehlen
unten der volle Commit-Hash.

Bisher haben wir den Fork [danielmader/KiCad_MCP](https://github.com/danielmader/KiCad_MCP)
genutzt (Tag `v0.9.5-fork.1`). Zum Umstellen in `args` nur die URL tauschen.
Die Umgebungsvariablen bleiben gleich.

Unter Windows ändern die neuen Variablen nichts, solange du sie nicht setzt.
Unter Windows haben wir den Server bisher nicht getestet.

### B1. IPC-API in KiCad einschalten (GUI)

**Einstellungen → Plugins → „KiCad API-Server aktivieren“** (englisch:
*Preferences → Plugins → Enable KiCad API server*) einschalten und
KiCad neu starten. Die Live-Tools brauchen außerdem ein **offenes Board im
PCB-Editor**.

Alternativ, bei geschlossenem KiCad: in `kicad_common.json` den Wert
`"api": {"enable_server": true}` setzen.

- Windows: `%APPDATA%\kicad\10.0\kicad_common.json`
- Linux nativ: `~/.config/kicad/10.0/kicad_common.json`
- Linux Flatpak: `~/.var/app/org.kicad.KiCad/config/kicad/10.0/kicad_common.json`

### B2a. Windows

Unter Windows findet der Server `kicad-cli`, KiCads Python, die Bibliotheken und
den Socket selbst, wenn KiCad im Standardpfad `C:\Program Files\KiCad\10.0`
liegt.

```powershell
claude mcp add --scope user kicad --env KICAD_MCP_SAFE_MODE=1 -- uvx --from "git+https://github.com/skfine24/KiCad_MCP.git@69ab32c82877f20c2b7fef1c3104b06fc0a93d88" kicad-mcp
```

```json
"kicad": {
  "type": "stdio",
  "command": "uvx",
  "args": ["--from", "git+https://github.com/skfine24/KiCad_MCP.git@69ab32c82877f20c2b7fef1c3104b06fc0a93d88", "kicad-mcp"],
  "env": { "KICAD_MCP_SAFE_MODE": "1" }
}
```

Liegt KiCad woanders, die Pfade wie unter Linux per Umgebungsvariable setzen
(siehe Tabelle in B2b).

### B2b. Linux

Unter Linux brauchst du mindestens Commit `69ab32c` (siehe [B0](#b0-welche-version)).
Ältere Versionen suchen KiCads Python und die 3D-Modelle nur unter Windows-Pfaden.
Dort schlagen deshalb alle Datei-basierten PCB-Werkzeuge fehl.

Umgebungsvariablen, die der Server auswertet:

| Variable | Wofür |
|---|---|
| `KICAD_CLI` | Exporte, ERC/DRC, Netzlisten |
| `KICAD_PYTHON` | Python mit `pcbnew` für Datei-basiertes PCB-Editing |
| `KICAD_API_SOCKET` | Live-Verbindung zur laufenden KiCad-GUI |
| `KICAD_SYMBOL_DIR`, `KICAD_FOOTPRINT_DIR` | Bibliothekssuche |
| `KICAD10_3DMODEL_DIR` | Kollisionsprüfung mit 3D-Modellen |
| `TMPDIR` | Temp-Ordner (beim Flatpak zwingend, siehe unten) |
| `KICAD_MCP_SAFE_MODE=1` | Zerstörerische Tools brauchen `confirm=True` (empfohlen) |
| `KICAD_MCP_NETLIST_DIR` | Netzlisten-Cache außerhalb des Projektordners, z. B. `~/.cache/kicad-mcp/netlists` (auch unter Windows nützlich) |

#### Natives Paket (zypper/apt/dnf)

`kicad-cli` und ein `python3` mit `pcbnew` sind normalerweise schon im PATH.
Es fehlen nur die Bibliotheken:

```sh
claude mcp add --scope user kicad \
  --env KICAD_SYMBOL_DIR=/usr/share/kicad/symbols \
  --env KICAD_FOOTPRINT_DIR=/usr/share/kicad/footprints \
  --env KICAD10_3DMODEL_DIR=/usr/share/kicad/3dmodels \
  --env KICAD_MCP_SAFE_MODE=1 \
  -- uvx --from "git+https://github.com/skfine24/KiCad_MCP.git@69ab32c82877f20c2b7fef1c3104b06fc0a93d88" kicad-mcp
```

Mit `python3 -c "import pcbnew; print(pcbnew.Version())"` prüfen, ob `pcbnew`
verfügbar ist. Je nach Distribution steckt es in einem eigenen Paket.

#### Flatpak (`org.kicad.KiCad`)

Das Flatpak bringt drei Hürden mit:
- Seine Programme liegen nicht im Host-PATH.
- Es hat ein eigenes, privates `/tmp`.
- Der IPC-Socket liegt deshalb nicht unter `/tmp/kicad/`.

**1. Wrapper-Skripte anlegen:**

```sh
mkdir -p ~/.local/bin ~/.cache/kicad-mcp/tmp
cat > ~/.local/bin/kicad-cli <<'EOF'
#!/bin/sh
exec flatpak run --command=kicad-cli org.kicad.KiCad "$@"
EOF
cat > ~/.local/bin/kicad-python <<'EOF'
#!/bin/sh
exec flatpak run --command=python3 org.kicad.KiCad "$@"
EOF
chmod +x ~/.local/bin/kicad-cli ~/.local/bin/kicad-python

# Prüfen (beide müssen die KiCad-Version ausgeben):
~/.local/bin/kicad-cli version
~/.local/bin/kicad-python -c "import pcbnew; print(pcbnew.Version())"
```

**2. Bibliotheken finden.** Die Symbole, Footprints und 3D-Modelle sind eigene
Flatpak-Erweiterungen:

```sh
flatpak list | grep org.kicad.KiCad.Library
```

Bei einer systemweiten Installation liegen sie unter
`/var/lib/flatpak/runtime/org.kicad.KiCad.Library.<Name>/x86_64/stable/active/files/`,
bei `--user` unter `~/.local/share/flatpak/runtime/...`.

**3. Server registrieren.** Das `TMPDIR` muss im Home liegen, damit das
Flatpak die erzeugten Skripte sehen kann. `/home/USER` ersetzen:

```json
"kicad": {
  "type": "stdio",
  "command": "uvx",
  "args": ["--from", "git+https://github.com/skfine24/KiCad_MCP.git@69ab32c82877f20c2b7fef1c3104b06fc0a93d88", "kicad-mcp"],
  "env": {
    "KICAD_CLI": "/home/USER/.local/bin/kicad-cli",
    "KICAD_PYTHON": "/home/USER/.local/bin/kicad-python",
    "KICAD_API_SOCKET": "ipc:///home/USER/.var/app/org.kicad.KiCad/cache/tmp/kicad/api.sock",
    "TMPDIR": "/home/USER/.cache/kicad-mcp/tmp",
    "KICAD_SYMBOL_DIR": "/var/lib/flatpak/runtime/org.kicad.KiCad.Library.Symbols/x86_64/stable/active/files/symbols",
    "KICAD_FOOTPRINT_DIR": "/var/lib/flatpak/runtime/org.kicad.KiCad.Library.Footprints/x86_64/stable/active/files/footprints",
    "KICAD10_3DMODEL_DIR": "/var/lib/flatpak/runtime/org.kicad.KiCad.Library.Packages3D/x86_64/stable/active/files/3dmodels",
    "KICAD_MCP_SAFE_MODE": "1"
  }
}
```

Den Socket-Pfad prüfen, während KiCad läuft und der API-Server aktiv ist:

```sh
ls -l ~/.var/app/org.kicad.KiCad/cache/tmp/kicad/api.sock
```

### B3. Prüfen

KiCad starten, ein Board im PCB-Editor öffnen, Claude Code neu starten und
nacheinander diese Tools aufrufen lassen:

| Tool | Erwartung |
|---|---|
| `get_kicad_version` | `kicad_cli` mit Version; `ipc.connected: true` und `open_board` mit dem Namen des Boards |
| `doctor` | Alle Checks `ok: true`; unter `libraries` die drei Pfade und `symbol_files` > 0 |
| `ipc_board_info` | Lagen, Footprint-Anzahl usw. des offenen Boards |
| `search_symbols` mit `query: "ESP32"` | Treffer aus der Bibliothek `MCU_Espressif` |

---

## Fehlersuche

| Symptom | Ursache / Lösung |
|---|---|
| Tools erscheinen nicht in Claude Code | Claude Code nicht neu gestartet, oder JSON-Fehler in `~/.claude.json`. Mit `claude mcp list` prüfen. |
| FreeCAD: `Failed to ping FreeCAD` | RPC-Server in FreeCAD nicht gestartet (A2), oder Port 9875 belegt. |
| FreeCAD: Warnung zu Versionen | Addon und `freecad-mcp` auf dieselbe Version bringen (`package.xml` ↔ `uvx freecad-mcp@X`). |
| KiCad: `ipc.connected: false` | API-Server aus (B1), kein Board im PCB-Editor offen, oder falscher `KICAD_API_SOCKET` (Flatpak!). |
| KiCad: `KiCad python with pcbnew not found` | `KICAD_PYTHON` fehlt, oder es läuft eine Version vor Commit `69ab32c` (Linux). |
| KiCad Flatpak: Fehler wie `No such file … /tmp/kicad-mcp/pcb_….py` | `TMPDIR` nicht gesetzt oder Ordner fehlt. Das Flatpak sieht das `/tmp` des Hosts nicht. |
| KiCad Flatpak: Export/Render meldet `returncode: 0`, aber `exists: false`, oder DRC liefert keine Zusammenfassung | Ausgabepfad liegt außerhalb von `$HOME` (z. B. unter `/tmp`). `kicad-cli` im Flatpak schreibt dann ins eigene `/tmp` der Sandbox. Ausgabe- und Report-Pfade immer unter `$HOME` wählen. |
| KiCad: `mechanical_check` meldet 3D-Modelle als fehlend, obwohl KiCad sie anzeigt | Ältere Boards verweisen auf `.wrl`, die aktuelle Bibliothek liefert nur `.step`. Ab Commit `69ab32c` weicht der Server dann wie KiCad auf `.step` aus. |
| KiCad: `doctor` zeigt `symbol_files: 0` | `KICAD_SYMBOL_DIR`/`KICAD_FOOTPRINT_DIR` falsch; Pfade mit `ls` prüfen. |
| KiCad Flatpak: `replace_footprints` meldet `footprint_load_failed` | Bekannter Fehler (Stand `69ab32c`): Der Server übergibt dem Python im Flatpak den Bibliothekspfad des Hosts. In der Sandbox liegen die Footprints aber unter `/app/extensions/Library/footprints`. Gemeldet in [skfine24/KiCad_MCP#1](https://github.com/skfine24/KiCad_MCP/pull/1). Bis dahin den Footprint in KiCad von Hand tauschen. |
| `ipc_open_board` öffnet unter Linux kein Board | Bekannte Grenze. Das Board in KiCad von Hand öffnen. |

## Grenzen und Sicherheit

- **KiCad 10:** Live steuerbar ist nur der PCB-Editor. Schaltpläne bearbeitet
  der Server direkt in der `.kicad_sch`-Datei. Danach ERC laufen lassen und die
  Datei in KiCad neu laden.
- **`KICAD_MCP_SAFE_MODE=1`** lassen, bis die Arbeitsweise vertraut ist. Viele
  Edit-Tools haben außerdem `dry_run`.
- **FreeCAD:** `execute_code` führt beliebigen Python-Code in FreeCAD aus.
  Ein eingeschränkter Modus ist in der freecad-mcp-Doku unter
  `docs/restricted-mode.md` beschrieben.
- Vor größeren KiCad-Änderungen das Projekt committen oder sichern.
- Die Bauteilsuche (DigiKey/LCSC usw.) im KiCad-Server ruft externe Shops auf,
  aber nur, wenn ein solches Tool tatsächlich benutzt wird.

## Lizenz

Diese Anleitung steht unter der Lizenz
[Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de).
Den vollständigen Lizenztext enthält die Datei [LICENSE](LICENSE).
