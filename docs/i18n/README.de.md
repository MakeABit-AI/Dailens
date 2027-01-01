# Dailens

[简体中文](../../README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch**

**Schreib in ChatGPT oder WorkBuddy Tagebuch, sammle Ideen und plane den nächsten Tag.** Dailens verknüpft Ideen aus deinem Tagebuch mit dem ursprünglichen Eintrag. So findest du auch Wochen später den genauen Wortlaut wieder und siehst, was aus der Idee geworden ist.

[Für ChatGPT herunterladen](https://raw.githubusercontent.com/MakeABit-AI/Dailens/main/Dailens-1.2.1-ChatGPT.zip) · [Für WorkBuddy herunterladen](https://raw.githubusercontent.com/MakeABit-AI/Dailens/main/Dailens-1.2.1-WorkBuddy.zip) · **v1.2.1** · Für den privaten, nicht kommerziellen Gebrauch kostenlos

## Vom Tagebucheintrag zur Idee

> Trag das in mein Tagebuch ein und speichere den letzten Satz auch als Idee.
>
> Heute habe ich eine Weile am Fenster gesessen und dem Regen zugehört. Dabei bin ich etwas zur Ruhe gekommen. Ich möchte das Regengeräusch aufnehmen und mir beim Schreiben anhören.

Dailens speichert den vollständigen Eintrag. Den letzten Satz findest du zusätzlich als eigene Idee mit einem Verweis auf die Quelle. So kannst du später daran anknüpfen.

| Was du vorhast | So kannst du es sagen |
| --- | --- |
| Die Quelle finden | Was habe ich an dem Tag geschrieben, als ich zum ersten Mal daran dachte, den Regen aufzunehmen? |
| Ein Projekt starten | Mach aus der Regenaufnahme ein kleines Projekt. Am Wochenende nehme ich erst mal eine Minute auf. |
| Den Tag neu planen | Ich habe schlecht geschlafen. Plane meinen Tag neu und gib für jede Aufgabe eine Anfangs- und Endzeit an. |
| Auf die Woche zurückblicken | Was habe ich diese Woche geschafft? Was hat mir neue Energie gegeben? |
| Einen persönlichen Monatsrückblick schreiben | Wie viel näher bin ich meinen Zielen diesen Monat gekommen? Welche Momente haben mir Freude gemacht? |

Du kannst den Tagesrückblick und den Plan vor dem Speichern bearbeiten. Antworte erst mit `确认` („Ich bestätige“), wenn du mit der aktuellen Vorschau einverstanden bist. Mit `先不记收支` pausierst du die Erfassung von Einnahmen und Ausgaben.

## Wähle deine Version

| | ChatGPT | WorkBuddy |
| --- | --- | --- |
| Geeignet für | Dieselben Einträge auf Smartphone und Computer | Nutzung vor allem am eigenen Computer |
| Voraussetzungen | ChatGPT oder Codex mit der Berechtigung, Sites und persönliche Plugins zu erstellen | WorkBuddy für den Desktop, [Node.js](https://nodejs.org/) ab 24.14 und die Berechtigung, lokale Skripte auszuführen |
| Speicherort | Datenbank deiner privaten Site in deinem Konto | Unverschlüsselt unter `.dailens/vault.sqlite` in deinem lokalen Benutzerverzeichnis |
| Anleitung im ZIP-Archiv | `INSTALL.md` | `dailens/README.md` |

Lade das passende ZIP-Archiv herunter. Beide Versionen verwenden getrennte Datenbanken. Die beiliegenden Anleitungen sind überwiegend auf vereinfachtem Chinesisch. Für das Datum der Einträge gilt die Pekinger Zeit (UTC+8).

### Installation in ChatGPT

Hänge das ZIP-Archiv in ChatGPT oder Codex an. Achte auf die oben genannten Berechtigungen. Falls sich das Archiv dort nicht lesen lässt, entpacke es und öffne den Ordner in Codex. Kopiere diese Anweisung in den Chat.

```text
Prüfe das Dailens-Paket. Erstelle nach der Anleitung in INSTALL.md in meinem Konto eine neue Site, auf die nur ich Zugriff habe, und eine leere Datenbank. Lass bestehende Apps unverändert. Prüfe nach der Installation die Verbindung und warte mit der Initialisierung.
```

Prüfe die Zugriffsrechte der Site und folge den Anweisungen, um das Plugin zu verbinden. Öffne einen neuen Chat und wähle das gerade installierte Dailens aus. Wenn du auf Smartphone und Computer dasselbe Konto und dasselbe Plugin verwendest, greifst du auf dieselben Einträge zu.

### Installation in WorkBuddy

Starte WorkBuddy nach der Installation von Node.js neu. Wähle unter „Skills → Skill hinzufügen → Skill hochladen“ das ZIP-Archiv aus und aktiviere Dailens. Falls du nur Ordner auswählen kannst, entpacke das Archiv und wähle den Ordner `dailens`, in dem die Datei `SKILL.md` direkt liegt. Erstelle eine neue Aufgabe und wähle Dailens aus.

```text
Prüfe die Dailens-Installation und sag mir, wie viele Werkzeuge verfügbar sind. Warte noch mit der Initialisierung.
```

Es sollten **35 Werkzeuge** verfügbar sein. Falls sich die Skripte nicht ausführen lassen, prüfe den lokalen MCP-Konnektor anhand der beiliegenden Anleitung. Diese Version läuft auf deinem Computer. Ist er ausgeschaltet, kann dein Smartphone nicht auf die lokale Datenbank zugreifen.

### Erste Schritte

Frag zuerst „Ist meine Datenbank schon initialisiert? Prüfe nur den Status.“ Wenn es deine neue, leere Datenbank ist, sag „Führe mich von Anfang an durch die Einrichtung.“ Falls bereits Einträge vorhanden sind, sag „Mach da weiter, wo wir aufgehört haben.“ Probiere es mit einem eigenen Tagebucheintrag aus. Öffne dann einen neuen Chat und frag „Zeig mir den genauen Wortlaut meines letzten Tagebucheintrags.“

## Datenschutz und Sicherung

- Die gewählte KI-Plattform verarbeitet deine Nachrichten und die zugehörigen Ergebnisse der Werkzeugaufrufe. Schütze deine Geräte und Konten vor fremdem Zugriff.
- Um eine Sicherung zwischen Smartphone und Computer zu übertragen, folge der Anleitung in `SYNC.md`. Exportiere einen Datenbankstand manuell, verschlüssele die Datei und lade sie in dein eigenes **privates Repository auf GitHub oder Gitee** hoch. Version 1.2.1 unterstützt weder die automatische Synchronisierung in beide Richtungen noch die Wiederherstellung mit einem Klick. Behalte die ursprüngliche Datenbank auch nach dem Herunterladen der Sicherung.
- Wenn du [ein Problem meldest](https://github.com/MakeABit-AI/Dailens/issues/new), nenne die Plattform, die Version, die Schritte zum Nachstellen und das erwartete Ergebnis. GitHub Issues sind öffentlich. Veröffentliche dort keine Tagebucheinträge, Sicherungen, geheimen Schlüssel oder persönlichen Kontaktdaten.

## Lizenz

Für den privaten, nicht kommerziellen Gebrauch ist Dailens kostenlos. Für die kommerzielle Nutzung brauchst du vorab eine kostenpflichtige schriftliche Lizenz. Beschreibe in deiner [Lizenzanfrage](https://github.com/MakeABit-AI/Dailens/issues/new?title=%E5%95%86%E4%B8%9A%E6%8E%88%E6%9D%83%E7%94%B3%E8%AF%B7) kurz den Einsatzzweck und die voraussichtliche Anzahl der Personen, die Dailens nutzen werden. Preise und Vertragsdetails werden vertraulich besprochen. Die vollständigen Bedingungen findest du im Paket in `LICENSE.txt` und `NOTICE.md`. Wenn du Dailens weiterempfehlen möchtest, teile den [Link zum Projekt](https://github.com/MakeABit-AI/Dailens).
