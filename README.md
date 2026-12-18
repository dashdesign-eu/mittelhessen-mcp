<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/mittelhessen-wordmark-dark.svg">
  <img src="assets/mittelhessen-wordmark.svg" width="300" alt="mittelhessen.app">
</picture>

# Deine Veranstaltungen im KI-Chat

Du organisierst einen Markt oder ein Vereinsfest? Beschreibe deiner KI, was du vorhast. Sie kann eine Veranstaltung für die Redaktion vorbereiten und den Status deiner Einreichung abfragen.

> „Unser Kinderflohmarkt ist am Samstag von 10 bis 14 Uhr in der Sporthalle. Was fehlt noch für den Eintrag?“

## Vorschau vom 18. Dezember 2026

| Zugang | Stand |
| --- | --- |
| Claude Code, Codex und Gemini CLI | Die Installation ist getestet. Für die Anmeldung über den lokalen Browser benötigen die Programme noch die neue Serverversion. |
| Remote-MCP über das Web | Der Server zeigt für die unterstützten Web-Adressen die Freigabeseite an. |
| Öffentliche Verzeichnisse | Die Einträge bei Anthropic, OpenAI und Google stehen noch aus. |

Bestehende Termine zu bearbeiten und die eigene Website abzugleichen ist in dieser Vorschau noch nicht allgemein verfügbar.

## Konto verbinden

1. Füge in einem kompatiblen KI-Client einen Remote-MCP-Server mit Streamable HTTP hinzu.

   `https://api.diestadt.app/mcp/account`

2. Melde dich über Mittelhessen an und prüfe die angezeigte Freigabe. Passwörter und Freigabecodes gehören niemals in den Chat.
3. Frage „Prüfe meine Mittelhessen-Verbindung und zeige mir meine Entwürfe.“ Der Client benötigt OAuth mit dynamischer Registrierung und eine unterstützte Rücksprungadresse.

## Was möchtest du erledigen?

| Dein Anliegen | Beispiel für den Chat |
| --- | --- |
| Event vorschlagen | „Mach aus diesem Programm einen Evententwurf. Zeig ihn mir vor dem Einreichen.“ |
| Einlass korrigieren | „Der Einlass ist um 18 Uhr. Der Beginn bleibt bei 19 Uhr. Bereite die Korrektur vor.“ |
| Rückmeldung prüfen | „Wie weit ist die Redaktion mit meinem Vorschlag?“ |

Eine Einreichung geht zur Prüfung an die Redaktion. Deine KI darf Änderungen erst nach deiner Bestätigung absenden. Du kannst die Verbindung in den Kontoeinstellungen der Mittelhessen-App trennen.

[Zur Mittelhessen-App](https://mittelhessen.app/) · [Support](https://mittelhessen.app/kontakt) · [Datenschutz](https://mittelhessen.app/datenschutz) · [AGB](https://mittelhessen.app/agb)

Hessen App GmbH

## Direkte Installation für Entwickler

Die Pakete kommen aus dem öffentlichen Repository der Hessen App GmbH. Die Installation über GitHub ist unabhängig von der Prüfung durch die Anbieter. Die Anmeldung findet anschließend bei Mittelhessen statt.

### Codex

```sh
codex plugin marketplace add dashdesign-eu/mittelhessen-mcp
codex plugin add mittelhessen@mittelhessen-app
```

### Claude Code

Ab Claude Code 2.1.275 kannst du die Quelle und das Plugin in einem Schritt hinzufügen.

```text
/plugin install mittelhessen --marketplace dashdesign-eu/mittelhessen-mcp
```

### Gemini CLI

```sh
gemini extensions install https://github.com/dashdesign-eu/mittelhessen-mcp
```

[Pakete und Versionshinweise](https://github.com/dashdesign-eu/mittelhessen-mcp/releases)
