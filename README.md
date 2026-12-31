# KI-Radiergummi

[Alle Varianten](plugins/README.md) · [ChatGPT / Codex](plugins/chatgpt/) · [Google Antigravity](plugins/antigravity/) · [Claude](plugins/claude/) · [Meta / Muse](plugins/meta/)

Version 1.5.1 · [Lizenz des Quellstands](LICENSE)

KI Radiergummi entfernt Floskeln und bewahrt deinen Schreibstil. Die 39 Prüfpunkte basieren auf „Wikipedia:Anzeichen für KI-generierte Inhalte“.

## Automatische Auswahl

Nach der Installation kann ChatGPT den Skill bei passenden Schreibaufträgen selbst auswählen. „Formuliere mir einen Text“ genügt, wenn das Thema aus dem Gespräch bekannt ist. Fehlen Thema und Empfänger, fragt der Skill danach. Für eine gezielte Auswahl kannst du KI Radiergummi im Chat ausdrücklich nennen. Die Entscheidung über die automatische Auswahl liegt bei ChatGPT.

[Installation für Claude](plugins/claude/README.md) im gesamten Konto oder lokal auf einem Computer.

## Inhaltstreue

Vor jeder Ausgabe gleicht der Skill den Entwurf mit dem Auftrag ab. Er prüft, ob Angaben fehlen oder neue Behauptungen, Leistungsversprechen, Fristen oder Quellen hinzugekommen sind. Bei unklaren Formulierungen soll die Bedeutung des Originals erhalten bleiben. Für geschäftliche Mitteilungen empfiehlt sich eine abschließende Kontrolle vor dem Versand.

## Was geprüft wird

Der [Skill](skills/ki-radiergummi/SKILL.md) enthält 39 Prüfpunkte nach [Wikipedia – Anzeichen für KI-generierte Inhalte, Stand 14. Dezember 2026](https://de.wikipedia.org/w/index.php?title=Wikipedia:Anzeichen_f%C3%BCr_KI-generierte_Inhalte&oldid=273038076). Die Nummern folgen den Abschnitten der Seite. Der Katalog ist im Plugin enthalten und wird bei Änderungen der Seite nicht automatisch aktualisiert. Bei Texten mit Wikipedia-Bezug prüft der Skill die Seite zusätzlich in ihrer aktuellen Fassung, wenn ein Abruf möglich ist. Die Gewichtung ordnet alle 39 Punkte nach ihrer Funktion. Ein eindeutiger Kopierrest kann entfallen. Bei stilistischen Hinweisen entscheiden Aussage, Ton und Zusammenhang. Die abschließende Selbstprüfung ist eine Anweisung an das Sprachmodell.

Die Regeln steuern die Textbearbeitung durch das Sprachmodell. Es gibt keine feste Wortverbotsliste und keinen Herkunftsnachweis. Fehlende Quellen, nicht sichtbare Einfügedaten und fremde Bearbeitungsverläufe lassen sich aus einem Text allein nicht überprüfen. Es besteht keine direkte Verbindung zu Wikipedia-Filtern oder Bots. Das Plugin ändert keine Wikipedia-Seiten. In der deutschsprachigen Wikipedia gelten die [Regeln zur KI-Nutzung](https://de.wikipedia.org/wiki/Wikipedia:K%C3%BCnstliche_Intelligenz).

## Beispiele aus dem Test

Die [zehn Vorlagen mit ihren Originalantworten](skills/ki-radiergummi/SKILL.md#zehn-beispiele-aus-der-praxis) zeigen die Überarbeitung von Werbetexten, Berichten, Kundenmails und persönlichen Nachrichten. Die Hinweise zu den Fällen 4 und 6 stehen getrennt von den unveränderten Antworten.

## Paket

Das Repository enthält den Quellstand des privaten Plugins. Für ein Update die Version in beiden Manifesten abgleichen und die Plugin-Dateien einschließlich des versteckten Ordners `.codex-plugin` archivieren. Ein GitHub-Commit allein ändert das gespeicherte Plugin nicht.

## Schlagwörter

**Humanizer Deutsch** · Deutscher Humanizer · German AI Humanizer · KI-Texte umschreiben · KI-Floskeln entfernen · Textüberarbeitung · natürlich schreiben

`humanizer` `humanizer-deutsch` `german-humanizer` `ai-humanizer` `deutsche-texte` `ki-texte` `ki-floskeln` `texte-umschreiben` `textoptimierung` `schreibassistent` `deutsch` `german` `writing-assistant` `codex` `codex-skill` `chatgpt` `chatgpt-plugin` `agent-skills`

## Lizenz

Kostenlose Nutzung, Anpassung und kostenlose Weitergabe sind erlaubt. Unveränderte Kopien behalten die Lizenz und Hinweise. Bearbeitungen müssen Original, Stromdesigner, Quelllink und Änderungen sichtbar nennen. Der Verkauf des Plugins, von Bearbeitungen und übernommenen Teilen ist verboten. Berufliche Nutzung und eigene Ergebnisse bleiben frei. Siehe [Lizenz](LICENSE).
