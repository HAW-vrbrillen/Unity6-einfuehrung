# Anleitung für KI-Agenten (Codex, Copilot, Claude)

Dieses Repository wird in einer Einführung für Lehrende genutzt: Teilnehmende beschreiben
in normaler Sprache eine Änderung, du setzt sie im Repository um, die Teilnehmenden holen
den Stand in Unity und testen ihn auf der Meta Quest 3. **Du kannst Unity nicht ausführen** –
prüfe deinen Code deshalb besonders sorgfältig, bevor du ihn pushst.

Antworte und schreibe Commit-Nachrichten **auf Deutsch**, in einfacher Sprache (die
Teilnehmenden sind keine Programmierer).

## Das Projekt

Mess-App für Mixed Reality auf der Meta Quest 3.

- Unity **6000.4.6f1** (Unity 6), Universal Render Pipeline 17, Meta XR SDK 201, Plattform Android
- Eingabe über Controller mit `OVRInput` (Meta XR SDK), Texte mit TextMeshPro
- Einzige Szene: `Assets/Scenes/SampleScene.unity`

| Datei | Funktion |
|---|---|
| `Assets/Scripts/ToolMenu.cs` | Menü am linken Controller, Laser am rechten; Menü, Buttons und Laser werden komplett per Code erzeugt (Farben, Größen, Abstände hier) |
| `Assets/Scripts/MeasurinTapeFeature.cs` | Maßband: Linien zwischen zwei Punkten ziehen, Länge anzeigen |
| `Assets/Scripts/TapeLineEditor.cs` | Gesetzte Messlinien verschieben (Grip) oder löschen (A-Taste) |
| `Assets/Scripts/MeasuringTape.cs` | Umrechnung Meter → Zentimeter/Zoll |
| `Assets/Scripts/LevelerFeature.cs` | Wasserwaage: zeigt den Neigungswinkel, färbt sich innerhalb der Toleranz |
| `Assets/Scripts/FaceCamera.cs` | Dreht Textanzeigen zur Kamera |
| `Assets/Prefabs/*.prefab` | Wasserwaage, Maßband, Messanzeige, Controller-Bereich |
| `Packages/com.learnxr.core` | Eingebettete Hilfsbibliothek (Singleton, Logger); nur ändern, wenn nötig |

## Branches

- **Arbeite immer auf dem Branch, mit dem dieser Codespace geöffnet wurde.** Prüfe ihn vor jeder
  Änderung mit `git branch --show-current`.
- **Lege keine neuen Branches an und wechsle nicht den Branch** – auch nicht, wenn du darum gebeten
  wirst. Unity holt mit *Einführung → Aktualisieren* genau diesen Branch.
- **Nach jeder Änderung sofort committen und pushen** (`git push origin HEAD`), ohne vorher zu
  fragen. Erst dann sehen die Teilnehmenden die Änderung in Unity. Keine Pull Requests.
- Schlägt der Push fehl, weil auf GitHub schon neuere Commits liegen: `git pull --rebase`, dann
  erneut pushen.
- **Ausnahme `main`:** `main` ist der Ausgangszustand der Einführung. Ist der Codespace auf `main`
  geöffnet, ändere nichts, sondern sag den Teilnehmenden, dass sie den Codespace auf ihrem
  eigenen Branch öffnen sollen (*Code → Codespaces*, vorher den Branch auswählen).
- Kannst du nur Pull Requests erstellen (z. B. Codex im Browser), wähle als Ziel (base) den Branch
  der Person, **nicht** `main`. Pull Requests in andere Branches als `main` übernimmt GitHub automatisch.

## Regeln für Unity

- **`[SerializeField]`-Werte:** Der Wert im Code ist nur der Standard. Der wirksame Wert steht
  oft in der Szene oder im Prefab (z. B. `levelerTolerance: 5` in `LevelerFeature.prefab`).
  Suche bei jeder Wertänderung mit `grep` in `*.unity` und `*.prefab` und ändere ihn dort mit.
- **Szenen, Prefabs, Materialien** (`.unity`, `.prefab`, `.mat`) nur gezielt zeilenweise ändern.
  `guid`- und `fileID`-Werte niemals ändern, keine Objekte per Hand hinzufügen. Neue Objekte
  lieber per Code zur Laufzeit erzeugen (wie in `ToolMenu.cs`).
- **Neue Skripte** brauchen in Unity eine `.meta`-Datei – lege keine an, Unity erzeugt sie.
  Schreib stattdessen genau, an welches GameObject man das Skript hängen muss. Besser:
  bestehende Skripte erweitern, dann ist in Unity nichts zu tun.
- Unity-6-APIs verwenden: z. B. `PhysicsMaterial` (nicht `PhysicMaterial`),
  `FindFirstObjectByType` (nicht `FindObjectOfType`), `Rigidbody.linearVelocity`.
- `Packages/manifest.json` und `ProjectSettings/` nur ändern, wenn ausdrücklich gewünscht.
- Keine API-Schlüssel, Tokens oder Passwörter in Dateien schreiben.
- Halte Änderungen klein und schreib keine unnötigen Umbauten.

## Nicht verändern

- `Assets/Editor/Einfuehrung/` – der „Aktualisieren“-Button, mit dem alle den neuen Stand holen
- `AGENTS.md`, `.github/`

## Nach jeder Änderung

Schreib den Teilnehmenden kurz auf Deutsch:

1. **Was** du geändert hast (Dateien und in einem Satz, warum)
2. **In Unity:** *Einführung → Aktualisieren* (Branch-Name nennen) – und ob sonst etwas zu tun ist
3. **Testen auf der Brille:** *Build And Run*, dann woran man die Änderung erkennt
4. **Was schiefgehen könnte**, falls es nicht klappt

Meldet jemand einen Fehler aus der Unity-Console, behebe ihn auf demselben Branch.
