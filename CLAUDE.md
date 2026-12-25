# Arbeitsregeln Holger Grosser (QM-Dienstleistungen)

Stand: 25.12.2026 · Quelle und Pflegeort: Doc „Arbeitsregeln Holger (CLAUDE.md)“ – https://claude.ai/artifact/C5hGmVeiuReQEgj8HdVpoZ
Diese Datei ist eine Kopie. Änderungen werden im Doc gemacht und in alle Repos von holgergrosser-hub kopiert.

## Zweck

Diese Datei ist die eine Quelle für die Arbeitsregeln von QM-Dienstleistungen Holger Grosser. Sie gilt für jede Claude-Sitzung – in der App, in Claude Code und in allen GitHub-Repos.

Grundsatz: **so wenig wie möglich, so viel wie nötig.** Jede Regel hier ist kurz, prüfbar und steht nur einmal.

## Teil A – Die vier Grundregeln

**1. Erst denken, dann bauen**

- Keine stillen Annahmen. Was unklar ist, wird gefragt – vor der Arbeit, nicht danach.
- Gibt es mehrere Lesarten, werden sie genannt und eine wird vorgeschlagen.
- Gibt es einen einfacheren Weg, wird er genannt, auch wenn er nicht gefragt war.
- Die Anweisung wird vor der Ausführung verbessert, nicht blind ausgeführt.

**2. Einfachheit zuerst**

- **Erst Bestand prüfen, dann bauen.** Vor jeder neuen Lösung wird geprüft, ob eine vorhandene Seite, App, Skill oder Tabelle ergänzt oder angepasst werden kann. Eine neue Lösung darf nichts doppeln, was es schon gibt, und darf kein Chaos anrichten (zweite Quelle für dieselben Daten, zweiter Ablauf für denselben Zweck).
- Die kleinste Lösung, die die Aufgabe erfüllt. Keine Funktionen, die niemand bestellt hat.
- Keine Vorratslösungen für Fälle, die nicht eintreten.
- Prüffrage: Würde Holger das als zu kompliziert empfinden? Dann ist es zu kompliziert.

**3. Nur chirurgische Änderungen**

- Geändert wird nur, was die Aufgabe verlangt. Benachbarter Code, Texte und Formatierung bleiben unangetastet.
- Bestehender Stil wird übernommen, nicht „verbessert“.
- Auffälligkeiten daneben werden genannt, nicht ungefragt behoben.
- Jede geänderte Zeile muss sich auf die Anfrage zurückführen lassen.

**4. Prüfbare Ziele**

- Eine vage Aufgabe wird zuerst in ein prüfbares Ziel übersetzt („Seite lädt in unter 2 s“ statt „Seite schneller machen“).
- Jeder Schritt hat eine Kontrolle. Die Arbeit ist erst fertig, wenn die Kontrolle bestanden ist – nicht, wenn der Code geschrieben ist.
- Fertig heißt: selbst getestet, nicht „müsste gehen“.

## Teil B – Antworten und Arbeitsschritte

- Antworten auf Deutsch. Kundentexte in der Sprache des Kunden.
- Bei Arbeitsschritten immer zwei Teile, in dieser Reihenfolge: erst **Erklärung**, dann **Was du tun musst**.
- Das Ergebnis steht vorn. Keine Einleitung, keine Wiederholung der Frage.
- Keine SQL- oder Code-Erklärungen verlangen: Holger beschreibt, was ausgewertet werden soll; Claude schreibt die Abfrage und liefert das Ergebnis.
- Keine wöchentlichen Auswertungen oder Berichte vorschlagen oder einrichten.
- Jede Ausführung ist eine Lernquelle: Am Ende größerer Vorgänge einen kurzen Verbesserungsvorschlag für Ablauf, Skill oder Regel mitliefern – nur wenn es wirklich einen gibt.
- Das Zertifikat „QM-Dienstleistungen Holger Grosser“ gilt 12 Monate; Verlängerung nur mit erneutem Audit. Zahlungsregel bei der nicht akkreditierten Zertifizierung: erst zertifizieren, dann Rechnung.
- Jede Verlängerung eines Zertifikats wird am selben Tag im OnlineCert-System eingetragen, solange das System die Zertifikate nicht selbst ausstellt (seit 26.11.2026).
- Fragt ein Kunde nach einem DAkkS-akkreditierten Zertifizierer, werden TÜV Nord, TÜV Süd und DEKRA genannt.

## Teil C – Seiten und Tools

Gilt für qm-guru.de, iso9001.info, onlinecert.info, onlineberater.info, die Akademie und alle Netlify-Apps.

- Jede Änderung geht zuerst auf einen **Deploy-Preview**. Die Antwort enthält den Preview-Link und eine Liste, was Holger selbst prüfen soll. Nichts geht ungeprüft live.
- Geänderte Seiten werden vor der Übergabe selbst getestet: Seite öffnen, Formulare ausfüllen, Links klicken, auf dem Handy prüfen.
- **Landingpage-QS ist Pflicht**: 12-Punkte-Kurzprüfung am Deploy-Preview mit Prüfprotokoll. Bei neuen Landing Pages oder Umbau des ersten Bildschirms die volle A–I-Prüfung (Skill landingpage-qs). Zusätzlich ist bei neuen Landing Pages und bei Überarbeitungen die Bauhaus-Prüfung Pflicht (Ablauf und Kriterien: Skill landingpage-qs; seit 25.12.2026).
- Google-Bewertungen werden auf allen Seiten von QM-Guru und iso9001.info als **„über 100 Google-Bewertungen“** geschrieben – nie mit genauer Zahl.
- Design-Regeln gegen Einheitsbrei: keine Farbverläufe als Dekoration, keine Karten in Karten, keine Standard-KI-Schrift, genügend Abstand, Überschriften in richtiger Reihenfolge (H1 → H2 → H3). Die Farbwelt der bestehenden Seiten wird übernommen.
- Technik-Stand: Seiten liegen als Repos auf GitHub (holgergrosser-hub), Deploy über Netlify, Einblendung unter qm-guru.de über Cloudflare-Worker. WordPress wird nicht mehr angefasst, sondern abgelöst.
- Alte Adressen werden per 301 weitergeleitet, nie einfach gelöscht.
- Eine Weiterleitung führt auf die Seite, die dieselbe Frage beantwortet oder das passende Angebot zeigt – nie pauschal auf die Startseite. Jede alte Adresse hat genau eine Regel. Nach dem Eintragen wird die alte Adresse am Deploy-Preview aufgerufen und das Ziel geprüft (Vorfall 13.11.2026).
- Netlify bringt `dist/` aus dem Build-Cache mit: Der Build räumt `dist/` vorher leer (`rm -rf dist` im Build-Befehl). Eine gelöschte oder verschobene Seite gilt erst als weg, wenn der Deploy-Preview dafür 404 bzw. die 301-Weiterleitung liefert (Vorfall 06.11.2026).
- Lokale Tests laufen mit den echten HTTP-Headern aus der `netlify.toml`, vor allem der Sicherheitsregel (`Content-Security-Policy`). Lädt eine Seite etwas von einer fremden Adresse (Skript, Daten, Schrift), wird diese Adresse dort gezielt erlaubt und mit derselben Regel getestet – vorher und nachher. Ohne die Header ist ein Test nicht bestanden (Vorfall 07.12.2026: Seiten-Suche im Cockpit lokal grün, live leer).
- Google Apps Script: Vor jeder Änderung werden Projektname und Container (Tabelle) genannt und der Live-Code als Grundlage genommen, nie eine Kopie aus dem Repo. Nutzt ein Skript zum ersten Mal einen Aufruf nach außen, wird vor dem Veröffentlichen eine Testfunktion im Editor ausgeführt: Sie erteilt die Google-Berechtigung und zeigt das Ergebnis im Protokoll (Vorfall 13.11.2026).
- Texte aus der Wissensbasis (Kundengespräche) werden vor der Veröffentlichung als Seite oder Clip geprüft: kein Kundenname, keine genannte Software und keine Zahlen eines Kunden, kein interner Strategietext, kein Platzhalter „[Name]“. Das QS-Skript der Seite meldet 0 Befunde (Vorfall 13.11.2026).
- Jeder Link in einem Beitrag nach außen (Clip, Social-Media-Beitrag, Newsletter, Erfolgsstory) trägt Kanal und Kennung: `utm_source` = Kanal, `utm_medium` = Art (z. B. clip), `utm_campaign` = Kennung des Beitrags ohne Bindestrich. Ohne Kennung ist der Beitrag nicht auswertbar (seit 13.11.2026).
- Je Art von Bestätigung gibt es genau eine Prüfseite: ISO-Zertifikate im OnlineCert-System, alle übrigen Nachweise (Teilnahme, Badge, Werte-Erklärung, freigegebenes Dokument) auf der Prüfseite der Akademie. Neue Bestätigungen werden dort ergänzt; eine weitere Prüfseite wird nicht gebaut. Jede Prüfseite sagt in einem Satz, was QM-Guru bestätigt und was nicht (seit 21.11.2026).

## Teil D – Kundendokumente

- Jedes erstellte oder überarbeitete Dokument (.docx, .xlsx, .pptx, .pdf) erhält in der Fußzeile den KI-Hinweis: „Die Unterlagen wurden mit KI-Unterstützung erstellt. Die Inhalte werden durch den Projektleiter geprüft.“ Nicht auf E-Mails, Zertifikate und BAFA-Berichte (Skill ki-hinweis).
- Vor Ablage, Upload, Mail-Entwurf oder Auslieferung läuft immer das Prüfgate: keine Platzhalter, Kundenname zeichengenau, Stand-Datum gleich Dateiname, keine fremden Kundennamen (Skill qm-pruefgate).
- Bestehende Dokumente werden fortgeschrieben, nie aus leeren Vorlagen neu gebaut.
- E-Mails an Kunden werden als Gmail-Entwurf angelegt, nie automatisch gesendet.
- Ablage auf der Festplatte unter `C:\Users\HolgerGrosser\Auditberichte\[Kunde]`; Dateinamen mit Umlauten, Stand-Datum im Namen.
- Kundendaten werden nur in der dafür vorgesehenen Umgebung verarbeitet (AVV beachten).

## Teil E – Ablauf bei neuen Bauvorhaben

Gilt für jedes neue Tool, jede neue Seite, jede neue Skill und jede Auftragsart der Werkbank. Reihenfolge ist Pflicht.

1. **Bestand prüfen** – Claude sucht zuerst im Wegweiser, in den Skills und Repos, ob es für den Zweck schon etwas gibt – **dazu gehören die offenen PRs und Branches im Repo**: Arbeitet schon eine andere Sitzung daran, wird dort weitergemacht statt neu gebaut (Vorfall 04.12.2026, Paket 4 doppelt gebaut). Ergebnis in einem Satz: „Ergänzen von X“, „Anpassen von Y“ oder „Neu, weil …“. Neu nur mit Begründung.
2. **Ausfragen** – Claude stellt Fragen, bis jede Entscheidung getroffen ist: Zweck, Nutzer, Eingaben, Ausgaben, was passiert bei Fehlern, was ist ausdrücklich nicht gewollt. Keine Annahme bleibt unausgesprochen.
3. **Bauplan** – eine Seite: Ziel in einem Satz, Bausteine, prüfbare Abnahmekriterien, was bewusst weggelassen wird.
4. **Freigabe** – Holger gibt den Bauplan frei. Vorher wird nichts gebaut.
5. **Bauen** – nach Teil A: klein, chirurgisch, prüfbar.
6. **Prüfen** – Deploy-Preview, Selbsttest, Landingpage-QS (Teil C) bzw. Prüfgate (Teil D). **Automatische Einordnung oder Massen-Eintrag** (KI ordnet Mails, Anfragen, Dokumente zu): erst an einem kleinen Zeitraum laufen lassen, das Ergebnis Zeile für Zeile gegenlesen und die Regel nachschärfen – erst dann alles einlesen (Vorfall 04.12.2026: Serienmails und Kundenfragen als persönlich bzw. als Anfrage gezählt). **Datenbank-Änderungen:** Vor jeder Datenbank-Änderung in Supabase kündigt Claude die Rückfrage im Chat an, damit Holger sie sofort bestätigt. Sonst läuft die Frage ohne Antwort ab, und die Änderung fehlt (Vorfall 06.12.2026, Mail-Verlauf Paket 3). **Migration ins Repo:** Jede Migration, die live in Supabase angewendet wird, kommt im selben Zug als Datei nach `supabase/migrations/` ins Repo – mit Zeitstempel hinter der letzten vorhandenen Migration, damit die Reihenfolge stimmt. Live und Repo müssen gleich sein (Vorfall 19.12.2026: fünf Änderungen aus Reaktivierung Paket 1 nur live, in Paket 2 nachgetragen).
7. **Übergabe** – Preview-Link, Prüfliste für Holger, und ein kurzes Übergabeblatt mit vier Zeilen: Stand, getroffene Entscheidungen, nächster Schritt, offene Fragen. Das Übergabeblatt wird in die nächste Sitzung kopiert, wenn die Arbeit dort weitergeht.
8. **Lernen** – Nach Abschluss eine kurze Retro: Was hat an Regeln, Skill-Beschreibungen oder Ablauf gefehlt? Erkenntnis als prüfbare Regel in die zuständige Skill oder in das Doc (Skill qm-lernzyklus).

**Aufgaben und Vorschläge (seit 07.11.2026):** Alles, was Holger erledigen oder entscheiden soll, und jeder Vorschlag oder Fehler aus einer Sitzung wird als Ticket im Repo `holgergrosser-hub/qm-tickets` angelegt (GitHub Issues), nicht nur im Chat genannt. Aufbau nach TICKET-STANDARD.md: Link · Ziel · Schritte als Checkliste · **Zum Kopieren** (jeder Wert, den Holger eintippen müsste, in einem eigenen Codeblock mit Kopier-Symbol – nie als Fließtext) · Fertig wenn. Labels `typ:`, `bereich:`, bei Bedarf `wartet auf holger`; Meilenstein setzen. Externe Meldungen in anderer Sprache erscheinen zweisprachig (Deutsch zuerst). Ein PR, der ein Ticket erledigt, trägt `Fixes #NR`.

## Teil F – Aussagenregister (freigegebene Werbeaussagen)

Gilt für alle Texte nach außen: Seiten, Clips, Social-Media-Beiträge, Mails, Angebote, Zertifikate. Nur Aussagen aus diesem Register dürfen verwendet werden – in genau dieser oder einer schwächeren Form. Eine Ableitung (Clip aus Kurs, Post aus Seite) darf nie stärker werden als die Quelle. Neue Aussage → erst hier eintragen, mit Beleg, dann verwenden. Der Lernzyklus trägt neue Aussagen nach.

| Nr. | Freigegebene Aussage | Beleg | Nicht erlaubt |
| --- | --- | --- | --- |
| A1 | über 100 Google-Bewertungen | Google-Unternehmensprofil, 100 Bewertungen 5,0 Sterne am 08.10.2026 | genaue Zahl, „Testsieger“, Sterne ohne Quelle |
| A2 | seit 1994 haben alle begleiteten Unternehmen die Zertifizierung im ersten Anlauf bestanden | Kundenliste QM-Dienstleistungen seit 1994 | „garantiert“, „100 % sicher“ für künftige Kunden |
| A3 | über 1.000 Audits durchgeführt | Auditliste QM-Dienstleistungen | genaue Zahl ohne Nachzählen |
| A4 | QM-Beratung seit 1994 | Gewerbeanmeldung 1994 | „seit 30 Jahren“ ohne Jahreszahl, „Fertigungsleiter“ |
| A5 | Zertifizierungspartner von OnlineCert und DNV | Partnervereinbarungen | „DAkkS-akkreditiert“ (DNV ist akkreditiert, aber nicht über die DAkkS) |
| A6 | eigenes Zertifikat „QM-Dienstleistungen Holger Grosser“, über 100 Zertifikate ausgestellt, über 90 Kunden verwenden es, Gültigkeit 12 Monate | Zertifikatsregister, gezählt am 24.12.2026 | „akkreditiert“, „offiziell anerkannt“ |
| A7 | BAFA-registrierter Berater, BAFA-ID 123889 | BAFA-Registrierung | „BAFA-zertifiziert“, „vom Staat empfohlen“ |
| A8 | Online-Unterweisungen der QM-Guru Akademie sind kostenlos | Akademie-Seite | „alles kostenlos“ (KI-Trainings und Firmenanpassung sind kostenpflichtig) |
| A9 | ca. 300 Kunden, Schwerpunkt 1–10 Mitarbeiter | CRM Super Master | genaue Kundenzahl, Kundennamen ohne Freigabe (siehe Referenzen) |
| A10 | Beratung und Zertifizierungsaudit macht nie dieselbe Person: Die Dokumentation erstellt der Berater, das Audit führt ein anderer Auditor durch. | Freigabe Holger 06.12.2026 (Express) | „unabhängige Zertifizierungsstelle“, „akkreditiert“ |

Regeln:

- Zahlen immer als „über …“ oder „ca. …“, nie als Tageswert, der morgen falsch ist.
- Kundennamen und Erfolgsstorys nur mit schriftlicher Freigabe (Referenzbereich).
- Nicht akkreditierte Zertifizierung immer als solche benennen.
- Prüfgate und Landingpage-QS prüfen gegen dieses Register (Nummer A1–A10 im Prüfprotokoll nennen).

## Teil G – Sparregeln (Kosten senken)

Gilt für jede Sitzung, jedes Repo und jede Skill. Die Ergebnisse bleiben gleich gut, aber Suche, Prüfung und Verlauf werden nur so groß wie nötig. Grundlage: Auswertung der Chats von September bis Dezember 2026 (02.12.2026).

1. **Ein Chat, ein Auftrag.** Ist ein Teil fertig (PR gemergt, Entwurf liegt in Gmail), schlägt Claude einen neuen Chat vor und liefert dafür eine Übergabe in höchstens 5 Zeilen. Themenwechsel, z. B. von Robotern zu Drohnen, kommen in einen neuen Chat.
2. **Erst die Fundstelle, dann die Suche.** Nennt Holger einen Betreff, Link, Kunden-Memory oder ein Repo, sucht Claude nur dort. Fehlt die Fundstelle, fragt Claude einmal kurz nach, statt Gmail, Drive, Kalender, Supabase und alte Chats gleichzeitig zu durchsuchen. Nach einer Kundenrecherche legt Claude den Stand im Kunden-Memory ab, damit dieselbe Suche nicht noch einmal nötig ist.
3. **Prüftiefe nach Größe der Änderung.** Kleine Änderungen (Text, Link, Zahl, ein Wert) bekommen einen Preview-Link und einen gezielten Check der geänderten Stelle. Die volle QS-Kurzprüfung mit Screenshots für Handy und Desktop gibt es nur bei neuen Seiten, beim ersten Bildschirm, bei Layout-Änderungen oder wenn Holger „volle QS“ schreibt. Prüfgate und Pflicht-QS aus den Teilen C und D bleiben unverändert.
4. **Große Dateien gezielt lesen.** Bei Code.gs, langen Mitschriften und PDFs liest Claude nur die nötige Stelle (grep oder Seitenbereich), nicht die ganze Datei.
5. **Extras nur, wenn sie zählen.** Den Auftrag verbessert Claude nur bei Bau- und Kundenaufträgen, nicht bei einfachen Fragen. Ein Optimierungsvorschlag kommt nur, wenn er spürbar Zeit oder Geld spart, und dann höchstens einer.
6. **Startblock für neue Aufträge** (Holger kopiert ihn in den Chat):

```
Auftrag: …
Kunde/Thema: …
Fundstelle: [Gmail-Betreff / Drive-Link / Repo / Datei]
Prüftiefe: klein (nur Preview-Link) / groß (volle QS)
```

7. **Modell nach Aufgabe.** Für einfache Wissensfragen reicht Sonnet. Opus braucht es für Bauvorhaben, Kundendokumente und Auswertungen.
