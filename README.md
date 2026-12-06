# tikiz-mods-site

Die Spieleliste für die Startseite von [tikiz.dev](https://tikiz.dev). Gepflegt von den Tikiz-Mods selbst.
tikiz.dev liest `games.json` auf `main` etwa einmal pro Stunde neu ein. Mehr ist nicht zu tun.

## games.json

Eine Liste `games`, in der Reihenfolge, in der die Spiele auf der Seite stehen. Je Spiel:

| Feld | Pflicht | Regel |
|---|---|---|
| `slug` | ja | Kleinbuchstaben, Ziffern, Bindestriche, 2 bis 40 Zeichen, einmalig. Wird zum Sprungziel `tikiz.dev/#<slug>`. |
| `title` | ja | Name des Spiels, höchstens 60 Zeichen. |
| `nexusUrl` | ja | Muss mit `https://www.nexusmods.com/` beginnen. Üblich: `https://www.nexusmods.com/profile/MematiX/mods?gameId=<Nexus-Spiel-ID>` |
| `steamUrl` | nein | Muss mit `https://store.steampowered.com/` beginnen. |
| `installUrl` | nein | Muss mit `https://github.com/tikiz-dev/` beginnen. Anleitung zum Installieren. |
| `modCount` | nein | Ganze Zahl von 1 bis 999. Fehlt sie, steht keine Zahl da. |
| `requires` | nein | Was man braucht, höchstens 60 Zeichen, zum Beispiel `BepInEx 5`. |
| `summary` | nein | Ein Satz auf Englisch aus Spielersicht, höchstens 200 Zeichen. |

Die Nexus-Spiel-ID steht auf `https://www.nexusmods.com/games/<spiel>` im Quelltext als `gameId=`,
oder in der Adresszeile, wenn man auf der Profilseite nach dem Spiel filtert.

## Wenn etwas nicht stimmt

Ein Spiel mit ungültigen Feldern lässt tikiz.dev weg. Ist die ganze Datei kaputt oder nicht erreichbar,
zeigt tikiz.dev eine eingebaute Ersatzliste. Prüfen: `python3 -m json.tool games.json`.
