# tikiz-mods-site

Spiele, Mods und Bilder für die Startseite von [tikiz.dev](https://tikiz.dev). Gepflegt von den Tikiz-Mods selbst.
tikiz.dev liest `games.json` und `mods.json` auf `main` etwa einmal pro Stunde neu ein. Mehr ist nicht zu tun.
Die Seite gibt es auf Englisch und Deutsch, Besucher schalten oben rechts um.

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
| `summaryDe` | nein | Derselbe Satz auf Deutsch, höchstens 200 Zeichen. Fehlt er, steht auf der deutschen Seite der englische. |
| `image` | nein | Titelbild des Spiels, genau `images/<slug>/<name>.webp`, üblich `images/<slug>/steam-header.webp` (Steam-Header 460 × 215). Wird ganz gezeigt, nicht zugeschnitten, mit dem Hinweis „Bild: Steam“. Fehlt es, steht dort das erste Mod-Bild. |

Die Nexus-Spiel-ID steht auf `https://www.nexusmods.com/games/<spiel>` im Quelltext als `gameId=`,
oder in der Adresszeile, wenn man auf der Profilseite nach dem Spiel filtert.

## mods.json

Eine Liste `mods`. Je Spiel erscheinen die Mods in der Reihenfolge der Datei, die wichtigsten also zuerst. Je Mod:

| Feld | Pflicht | Regel |
|---|---|---|
| `game` | ja | Der `slug` eines Spiels aus `games.json`. Mods zu unbekannten Spielen werden nicht gezeigt. |
| `slug` | ja | Kleinbuchstaben, Ziffern, Bindestriche, 2 bis 40 Zeichen, je Spiel einmalig. |
| `name` | ja | Name wie auf Nexus, zum Beispiel `Tikiz Trolley Bay`, höchstens 60 Zeichen. |
| `nexusUrl` | ja | Die Nexus-Seite der Mod, genau in der Form `https://www.nexusmods.com/<spiel>/mods/<nummer>`. |
| `image` | nein | Pfad im Repo, genau in der Form `images/<game>/<slug>.webp`. Fehlt es, steht die Mod ohne Bild da. |
| `summaryEn` | ja | Ein Satz auf Englisch aus Spielersicht, höchstens 200 Zeichen. |
| `summaryDe` | ja | Derselbe Satz auf Deutsch, höchstens 200 Zeichen. |
| `version` | nein | Aktuelle Version, höchstens 20 Zeichen, zum Beispiel `1.4.0.1`. Fehlt sie, steht keine da. |

Bilder: nur echte Screenshots aus dem Spiel, bearbeiten ist erlaubt (Zuschnitt, Pfeil, Mod-Name im Bild). Ein Bild
ersetzt man, indem man die Datei unter demselben Namen neu pusht.
WebP im Seitenverhältnis 16:9, am besten 960 × 540 Pixel, höchstens 200 KB, zum Beispiel
`cwebp -q 80 -resize 960 540 titel.png -o images/pc-store-together/trolley-bay.webp`. Ist `image` gesetzt, die Datei
aber nicht da, bleibt die Bildfläche leer. Deshalb Bild und Eintrag im selben Commit pushen.

Beispiel:

```json
{
  "mods": [
    {
      "game": "pc-store-together",
      "slug": "trolley-bay",
      "name": "Tikiz Trolley Bay",
      "nexusUrl": "https://www.nexusmods.com/pcstoretogether/mods/44",
      "image": "images/pc-store-together/trolley-bay.webp",
      "summaryEn": "Two parking bays for the trolleys: push one over a bay, let go, and it glides into place.",
      "summaryDe": "Zwei Parkbuchten für die Rollwagen: drüberschieben, loslassen, und er gleitet hinein.",
      "version": "1.4.0.0"
    }
  ]
}
```

## Wenn etwas nicht stimmt

Ein Spiel oder eine Mod mit ungültigen Feldern lässt tikiz.dev weg. Ist die ganze Datei kaputt oder nicht erreichbar,
zeigt tikiz.dev für `games.json` eine eingebaute Ersatzliste und für `mods.json` die Spiele ohne einzelne Mods.
Prüfen: `python3 -m json.tool games.json && python3 -m json.tool mods.json`.
