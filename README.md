# Marketing Tool

Notizen, Aufgaben, Erinnerungen, Kalender, Inhaltsplan und Insights in einer HTML-Datei. Ohne Server, ohne Konto.

## Starten

`index.html` im Browser öffnen. Oder über GitHub Pages:

1. Neues Repository auf GitHub anlegen und alle Dateien aus diesem Ordner hochladen.
2. Im Repository **Settings > Pages** öffnen, bei **Source** „Deploy from a branch“ und dann den Branch `main` mit `/ (root)` wählen.
3. Nach kurzer Zeit steht dort die Adresse des Tools.

Im kostenlosen GitHub-Tarif muss das Repository dafür öffentlich sein. Besucher sehen nur ein leeres Tool, denn deine Inhalte liegen in deinem Browser.

**Entscheide dich für einen Weg.** Die geöffnete Datei und die GitHub-Adresse speichern getrennt. Wechseln kannst du mit einer Sicherung.

## Sicherung und Umzug

Unter **Einstellungen** lädst du eine Sicherung herunter und liest sie auf dem neuen Gerät wieder ein. Lade Sicherungen nie ins Repository hoch.

Wenn du die Browserdaten löschst, sind auch deine Inhalte weg. Im privaten Fenster bleibt nichts gespeichert.

## Erinnerungen

Das Tool erinnert dich, solange es geöffnet ist. Für alles andere lädst du die Kalenderdatei (`.ics`) und öffnest sie mit deinem Handy- oder Computerkalender.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | Das ganze Tool |
| `manifest.webmanifest`, `icon*` | Installation als App, Symbol |
| `sw.js` | Start ohne Internet |
| `.gitignore` | Hält Sicherungen aus dem Repository heraus, wenn du mit Git arbeitest |
