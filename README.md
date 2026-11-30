# 🐿️ Murmeltier-Berglauf

Ein kleines browserbasiertes Lernspiel: Das Murmeltier läuft über einen Bergweg, wechselt zwischen drei Bahnen, weicht Hindernissen aus und sammelt Brezn mit Quizfragen. Das Spiel kann auf GitHub Pages gehostet und – mit passender SCORM-Konfiguration – in einem SCORM-fähigen Lernmanagementsystem eingesetzt werden.

## Projektdateien

Lege die Dateien in dieser Struktur ab:

```text
murmeltier-berglauf/
├── index.html
├── murmeltier.svg
├── fragen_magnetismus.json
├── imsmanifest.xml          # falls als SCORM-Paket verwendet
└── vendor/
    └── katex/
        ├── katex.min.css
        ├── katex.min.js
        ├── contrib/
        │   └── auto-render.min.js
        └── fonts/
            └── …
```

Die Dateinamen und Pfade müssen mit den Angaben in `index.html` übereinstimmen. Insbesondere lädt die hier vorgesehene Themenkonfiguration `fragen_magnetismus.json` und die Spielfigur `murmeltier.svg`.

## Lokal starten

Die Seite muss über einen lokalen Webserver geöffnet werden, weil der Browser JSON- und SVG-Dateien mit `fetch()` lädt. Ein Doppelklick auf `index.html` (`file://`) kann diese Anfragen blockieren.

Zum Beispiel mit Python im Projektordner:

```bash
python -m http.server 8000
```

Öffne anschließend <http://localhost:8000> im Browser. Alternativ kannst du einen lokalen Entwicklungsserver deiner Umgebung verwenden.

## GitHub Pages veröffentlichen

1. Erstelle ein GitHub-Repository und lade die Projektdateien in dessen Hauptverzeichnis hoch.
2. Öffne **Settings → Pages**.
3. Wähle **Deploy from a branch**, den Branch `main` und den Ordner `/(root)`.
4. Speichere die Einstellung und öffne die angezeigte Pages-Adresse.

GitHub Pages stellt statische Dateien bereit. Kontrolliere bei Ladeproblemen die Browser-Konsole und prüfe Groß- und Kleinschreibung in Dateinamen und Pfaden.

## Themen und Fragen bearbeiten

Die Fragen liegen getrennt vom Spielcode in JSON-Dateien. So können Inhalte für andere Themen oder Jahrgangsstufen angepasst werden, ohne die Spielmechanik umzuschreiben. Für ein weiteres Thema kannst du etwa `fragen_mechanik.json` anlegen und die Themenauswahl bzw. Dateizuordnung in `index.html` um den passenden Eintrag ergänzen. Der Name im Spiel muss mit dem tatsächlichen JSON-Dateinamen übereinstimmen.

Das Magnetismus-Beispiel hat diese Grundstruktur:

```json
{
  "version": 1,
  "language": "de-BY",
  "levels": [
    {
      "id": "jahrgang-7",
      "label": "Jahrgangsstufe 7 – Natur und Technik",
      "questions": [
        {
          "id": "7-mag-01",
          "prompt": "Welche Stoffe werden von einem gewöhnlichen Magneten angezogen?",
          "choices": [
            "Eisen, Nickel und Kobalt",
            "Holz, Glas und Papier",
            "Kupfer, Aluminium und Kunststoff"
          ],
          "answerIndex": 0,
          "explanation": "Eisen, Nickel und Kobalt gehören zu den ferromagnetischen Stoffen."
        }
      ]
    }
  ]
}
```

Hinweise:

- `id` sollte innerhalb der Datei eindeutig sein.
- `label` ist die Beschriftung der Jahrgangsstufe in der Auswahl.
- `prompt` enthält die Frage; `choices` enthält die Antwortmöglichkeiten.
- `answerIndex` ist **nullbasiert**: `0` bezeichnet die erste Antwort, `1` die zweite usw.
- `explanation` ist die Rückmeldung nach der Antwort.
- Die Datei muss gültiges JSON sein: Zeichenketten in doppelten Anführungszeichen, keine Kommentare und kein Komma nach dem letzten Eintrag.
- Wenn eine Frage Formeln enthält, können KaTeX-Ausdrücke wie `\\(E_k = \\frac{1}{2}mv^2\\)` verwendet werden, sofern die lokale KaTeX-Einbindung in `index.html` aktiv ist.

Nach Änderungen an JSON kannst du die Datei mit einem JSON-Validator prüfen.

## KaTeX lokal einrichten

Das Spiel kann KaTeX lokal für die Darstellung mathematischer Formeln laden. Lade die aktuelle Distribution von der offiziellen Release-Seite herunter:

<https://github.com/KaTeX/KaTeX/releases/latest>

Lege die CSS-, JavaScript- und Schriftdateien unter `vendor/katex/` ab. Die Ordnerstruktur muss zu den Verweisen in `index.html` passen. Wenn du KaTeX nicht verwenden möchtest, entferne die KaTeX-Verweise und den Aufruf der Formeldarstellung im Spielcode; gewöhnlicher Text funktioniert weiterhin.

## Bedienung

- **Links/rechts:** Pfeiltasten `←` und `→` oder `A` und `D`.
- **Touchgeräte:** die Bildschirm-Pfeiltasten verwenden.
- Hindernissen ausweichen und Brezn einsammeln, um eine Aufgabe zu erhalten.
- Eine richtige Antwort gibt Zusatzpunkte.

## SCORM-Hinweise

`imsmanifest.xml` allein macht die Anwendung noch nicht automatisch zu einem vollständigen oder geprüften SCORM-Paket. Das ZIP-Paket muss alle benötigten Dateien enthalten und ein gültiges Manifest auf der obersten Ebene besitzen. Für diese Spielversion gehören mindestens `index.html`, `murmeltier.svg`, die verwendete Fragen-JSON, die KaTeX-Dateien (falls verwendet) und `imsmanifest.xml` in das Paket.

Die SCORM-Anbindung im JavaScript und das Manifest müssen zusammenpassen (SCORM-Version, Startdatei und gemeldete Status-/Punktwerte). Teste das ZIP vor dem Einsatz mit einem SCORM-Testwerkzeug oder in einer Testumgebung des Lernmanagementsystems. Die Verfügbarkeit und die erforderliche SCORM-Version sind von der jeweiligen Plattform- und Kurskonfiguration abhängig. GitHub Pages selbst ist ein Webhoster und kein SCORM-Lernmanagementsystem.

## Hinweise zu Grafiken und Inhalten

Verwende für eine Veröffentlichung nur Grafiken und Inhalte, für die du die nötigen Rechte besitzt. Die SVG-Figur kann im Repository unter `murmeltier.svg` liegen; achte darauf, dass ihre Gruppen-IDs für die Animation mit dem JavaScript/CSS übereinstimmen, insbesondere `leg-left` und `leg-right`.

## Fehlerbehebung

- **Spiel startet nicht:** Öffne die Browser-Konsole und kontrolliere, ob alle Dateien geladen werden.
- **Fragen fehlen:** Prüfe den JSON-Dateinamen, den Pfad, die gültige JSON-Syntax und ob die gewählte Stufe Fragen enthält.
- **Murmeltier fehlt:** Prüfe, dass `murmeltier.svg` im erwarteten Ordner liegt und die Groß-/Kleinschreibung stimmt.
- **Formeln erscheinen unformatiert:** Kontrolliere, dass KaTeX-Dateien samt Fonts am erwarteten Ort liegen und die Dateipfade in `index.html` stimmen.
- **SCORM meldet keinen Status:** Prüfe das Paket im LMS beziehungsweise SCORM-Testwerkzeug und kontrolliere, dass Manifest und JavaScript dieselbe SCORM-Version verwenden.
