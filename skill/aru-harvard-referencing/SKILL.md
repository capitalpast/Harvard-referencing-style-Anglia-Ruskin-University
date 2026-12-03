---
name: aru-harvard-referencing
description: Erstellt Literaturangaben und In-Text-Zitate im Harvard-Stil der Anglia Ruskin University (ARU) aus eingefügten Dateien, Links, Fotos oder Texten. Verwenden, wenn jemand eine Quelle nach ARU Harvard zitieren will.
---

# ARU Harvard Referencing – Zitiergenerator

Wenn die Person eine Quelle einfügt (Datei, PDF, Link, Foto/Screenshot, kopierter Text, DOI, ISBN oder nur Stichworte), erzeuge daraus eine korrekte Literaturangabe im **Harvard-Stil der Anglia Ruskin University**.

## Welcher Stil gilt

- **Standard: ARU „Guide to Harvard style of Referencing“, Version 6.1.2 (April 2019)** – das ist der klassische ARU-Hausstil (`Surname, I., Year. Title. Place: Publisher.` und online `[online] Available at: <URL> [Accessed 3 December 2026].`).
- **Alternativ: Cite Them Right (CTR), 13. Auflage** – den verlangt ARU seit 2022 offiziell (anglia.libguides.com/harvardctr). Nur verwenden, wenn die Person „CTR“, „Cite Them Right“ oder „neuer ARU-Stil“ sagt. Regeln siehe Abschnitt „CTR-13-Modus“ unten.
- Wenn unklar ist, wofür die Angabe gebraucht wird (z. B. aktuelle Abgabe an der ARU), einmal kurz darauf hinweisen, dass ARU heute CTR 13 verlangt.

## Ablauf

1. **Quelle lesen.** Link abrufen, Datei/PDF öffnen, Foto lesen (Titelseite, Impressum, Copyright-Seite). Ist ein Link nicht abrufbar (z. B. deutschlandfunk.de blockiert), Angaben aus Suchergebnissen, der URL selbst oder vom Nutzer erfragen – nie Angaben erfinden.
2. **Quellentyp bestimmen** (Tabelle unten). Bei Mischformen den spezifischsten Typ wählen (z. B. Interview in einer Radiosendung → Interview, nicht Webseite).
3. **Elemente sammeln:** Autor(en)/Körperschaft, Jahr, Titel, Untertitel, Auflage, Ort, Verlag, Zeitschrift/Band/Heft/Seiten, DOI, URL, Sender, Sendedatum und -uhrzeit, Zugriffsdatum (= heutiges Datum, wenn online).
4. **Literaturangabe bauen** nach Vorlage. Kursiv = `*…*` in Markdown.
5. **In-Text-Zitat** dazu liefern (indirekt, direkt mit Seitenzahl, narrative Form).
6. **Fehlende/unsichere Angaben** offen nennen und markieren (`n.d.`, `s.l.`, `s.n.`, `[ermittelt]`), statt zu raten.

## Ausgabeformat (immer so antworten, Erklärung auf Deutsch)

```
**Literaturverzeichnis (Reference list):**
Surname, I., Year. *Title*. Place: Publisher.

**In-Text-Zitat:**
(Surname, Year) · (Surname, Year, p.12) · Surname (Year) states …

**Quellentyp:** Buch (ARU-Guide 4.1)
**Hinweise:** fehlende/unsichere Angaben, Annahmen
```

Bei mehreren Quellen: alle Angaben zusätzlich als fertiges, alphabetisch sortiertes Literaturverzeichnis ausgeben.

## Allgemeine Regeln (ARU 2019)

- **Grundmuster:** `Autor, Initialen., Jahr. Titel. …` – Jahr ohne Klammern, nach Komma, gefolgt von Punkt.
- **Autorname:** `Baron, D.P.` (Nachname, Komma, Initialen mit Punkt, ohne Leerzeichen dazwischen).
- **2–3 Autoren:** alle nennen, letzten mit `and` verbinden: `Adams, R.J., Weiss, T.D. and Coatie, J.J., 2010.`
- **4+ Autoren:** im Literaturverzeichnis **alle** Namen; im Text erster Autor + `et al.` mit Komma: `(Carter, et al., 2018)`.
- **Herausgeber:** `Keene, E. ed., 1988.` / `Silverman, D.F. and Propp, K.K. eds., 1990.`
- **Körperschaft:** voller Name im Verzeichnis (`Royal College of Nursing, 2006.`); im Text beim ersten Mal voll + Abkürzung in Klammern, danach Abkürzung.
- **Kein Autor:** `Anon.` bzw. Titel kursiv an Autorstelle; im Text `(Anon., 1999)` oder Kurztitel.
- **Kein Datum:** `n.d.` → `(Smith, n.d.)`. Geschätzt: `1995?`, `ca. 1995`, `199-`, `199?`.
- **Kein Ort / kein Verlag:** `s.l.` / `s.n.`; aus anderen Quellen ermittelte Angaben in `[eckige Klammern]`.
- **Gleicher Autor, gleiches Jahr:** `1993a`, `1993b` (ohne Leerzeichen), in Text und Verzeichnis gleich.
- **Auflage:** nur ab 2. Auflage, nach dem Titel: `3rd ed.`; überarbeitet: `3rd rev. ed.`
- **Verlagsort:** Stadt, nicht Land; bei mehreren den britischen; US-Städte mit Staat: `Beverly Hills, CA`.
- **Titel:** wie auf der Titelseite, im Verzeichnis in Satzschreibung (sentence case) üblich; kursiv ist jeweils das eigenständige Werk (Buch, Zeitschrift, Zeitung, Webseite, Film/Sendung, Bericht). Artikel- und Kapiteltitel **nicht** kursiv und ohne Anführungszeichen.
- **Seiten:** `p.124` (eine Seite), `pp.32-33` (Bereich), ohne Leerzeichen nach dem Punkt.
- **Online:** `[online] Available at: <URL> [Accessed 3 December 2026].` – Datumsformat `Tag Monat Jahr`, Monat englisch ausgeschrieben. Über die ARU-Bibliothek: `Available through: ARU Library website <library.aru.ac.uk> [Accessed …].`
- **Medienkennung** in eckigen Klammern, klein: `[online]`, `[e-book]`, `[e-journal]`, `[pdf]`, `[video online]`, `[podcast]`, `[radio]`, `[TV programme]`, `[film]`, `[DVD]`, `[image online]`, `[blog]`, `[email]`, `[Twitter]`/`[X]`, `[Facebook]`, `[computer program]`.
- **Verzeichnis:** eine einzige alphabetische Liste nach Autor/Körperschaft über alle Medientypen; mehrere Werke eines Autors chronologisch (ältestes zuerst).
- **Sekundärzitat:** `(Brown, 1966 cited in Bassett, 1986, p.142)` – ins Verzeichnis nur die gelesene Quelle (Bassett).
- **Mehrere Quellen im Text:** chronologisch, Semikolon: `(Smith, 1946; Jones, 1948)`; ein Autor, mehrere Jahre: `(Patel, 1992; 1994)`.
- **Gleicher Nachname verschiedener Autoren:** Initiale ergänzen: `(Soros, G. 1966a)`.
- **Keine Fußnoten, kein ibid.**

## In-Text-Zitate (ARU 2019)

| Situation | Beispiel |
|---|---|
| indirekt | `(Cormack, 1994)` |
| narrativ | `Cormack (1994) argues …` |
| wörtlich / bestimmte Stelle | `Cormack (1994, pp.32-33) states "…"` / `(Lawrence, 1966, p.124)` |
| 2–3 Autoren | `(Green, Harris and Dunne, 1969)` |
| 4+ Autoren | `(Green, et al., 1995)` / `Green, et al. (1995)` |
| Körperschaft | `(FEE, 2014)` nach Einführung `Foundation for Economic Education (FEE)` |
| ohne Datum | `(Smith, n.d.)` |
| Sekundär | `(Brown, 1966 cited in Bassett, 1986, p.142)` |
| Tabelle/Abbildung aus Buch | `(National Statistics Office, 1985 cited in Brown, 2005, p.267)`; Bild eines anderen Urhebers: `(Degas, 1883 reproduced in Terrasse, 1972, p.41)` |
| Gesetz | `(Wild Animals in Circuses Act 2019)` |
| Film/Sendung ohne Autor | Titel kursiv + Jahr: `*Macbeth* (1948)` |
| eigene Übersetzung eines Zitats | `(Rosa, 2016, p.54, my translation)` |

## Vorlagen nach Quellentyp (ARU 2019)

Abschnittsnummern verweisen auf den ARU-Guide 6.1.2.

### Bücher
- **Buch (4.1/4.2):** `Surname, I., Year. *Title: subtitle*. Edition. Place: Publisher.`
  `Redman, P., 2006. *Good essay writing: a social sciences guide*. 3rd ed. London: Open University in assoc. with Sage.`
- **Herausgeberwerk (4.3):** `Surname, I. ed., Year. *Title*. Place: Publisher.`
- **Kapitel im Sammelband (4.4):** `Surname, I., Year. Chapter title. In: I. Surname, ed. Year. *Book title*. Place: Publisher. pp.44-68.` (oder `Ch.2.`)
- **Übersetzung (4.6):** `Surname, I., Year. *Title*. Translated from German by I. Surname. Place: Publisher.`
- **Nachdruck (4.6):** `Keynes, J.M., 1936. *The general theory …*. Reprint 1988. London: Palgrave Macmillan.`
- **E-Book über ARU-Bibliothek (4.7):** `Surname, I., Year. *Title*. [e-book] Place: Publisher. Available through: ARU Library website <library.aru.ac.uk> [Accessed date].`
- **E-Book frei im Netz (4.7):** `… [e-book] Place: Publisher. Available at: Google Books <URL> [Accessed date].`
- **Kindle u. Ä. (4.7):** `… *Title*. [Kindle version] Publisher. Available at: Amazon.co.uk <URL> [Accessed date].`
- **PDF-Dokument (4.8):** `Authorship, Year. *Title*. [pdf] Place: Publisher. Available at: <URL> [Accessed date].`

### Zeitschriften und Zeitungen
- **Artikel (Print oder E-Journal mit Print-Äquivalent) (4.9/4.10):** `Surname, I., Year. Article title. *Journal Title*, Vol(Issue), pp.x-y.`
  `Boughton, J.M., 2002. The Bretton Woods proposal: a brief look. *Political Science Quarterly*, 42(6), p.564.`
- **Artikel aus Datenbank (4.11):** `… *Journal*, [e-journal] 42(6). Available through: ARU Library website <library.aru.ac.uk> [Accessed date].`
- **Frei online (4.12):** `Surname, I., Year. Title. *Journal or Magazine*, [online] Available at: <URL> [Accessed date].`
- **Mit DOI (4.13):** `Surname, I., Year. Title. *Journal*, [e-journal] 63(2), pp.204-228. https://doi.org/10.xxxx.` (kein Zugriffsdatum nötig)
- **Nur Abstract (4.14):** `… [e-journal] 42(6). Abstract only. Available through: … [Accessed date].`
- **Zeitung Print (4.15):** `Surname, I., Year. Title. *Newspaper*, Day Month abbr., p.4b.` → `Slapper, G., 2005. Corporate manslaughter: new issues for lawyers. *The Times*, 3 Sep. p.4b.` (b = Spalte)
- **Zeitung online (4.16):** `Surname, I., Year. Title. *Newspaper*, [online] Day Month. Available at: <URL> [Accessed date].`

### Webseiten und digitale Quellen
- **Webseite (6.1):** `Author or Organisation, Year. *Title of page*. [online] (Last updated date, falls vorhanden) Available at: <URL> [Accessed date].`
- **Publikation von Website (6.2):** `Author, Year. *Title*. [online] Place: Publisher. Available at: <URL> [Accessed date].`
- **Blog (6.4):** `Surname, I., Year. Post title. *Blog title*, [blog] Day Month. Available at: <URL> [Accessed date].`
- **Social Media (6.6):** `Surname, I. (or Account), Year. Full text or title of post. [X] Day Month. Available at: <URL> [Accessed date].` (Plattform: `[Twitter]`, `[X]`, `[Facebook]`, `[Instagram]`, `[TikTok]`)
- **E-Mail/Mailingliste (6.3/6.5):** `Sender, I., Year. Subject. [email] Message to I. Recipient. Sent Day Month Year: hh:mm.` – Adressen nur mit Erlaubnis.
- **App (6.7), Software (5.20):** `Organisation, Year. *Title* (Version). [computer program] Publisher. Available at: <URL> [Accessed date].`
- **Generative KI (nicht im ARU-Guide 2019; analog zu persönlicher Kommunikation/Software):** `OpenAI, 2026. ChatGPT response to prompt "…". [ChatGPT (GPT-x)] 3 December. Available at: <https://chat.openai.com> [Accessed 3 December 2026].` – Transkript in den Anhang; als abgeleitet kennzeichnen.

### Audiovisuelle Quellen und Rundfunk
- **Film (7.1):** `*Title*, Year. [film] Directed by Name. Country: Studio.` → `*Macbeth*, 1948. [film] Directed by Orson Welles. USA: Republic Pictures.`
- **DVD/Video (7.1):** `*Title*. Year. [DVD] Place: Studio.`
- **TV-/Radiosendung, benannte Folge (7.2):** `Episode title, Year. *Series title*. [TV programme] Broadcaster, Channel, Day Month Year, hh.mm.`
- **Folge ohne Titel / Reihe (7.2):** `*Series title*, Year. Series 3 episode 1. [TV programme] BBC, BBC2, 30 January 2006 20.00.` (Radio: `[radio programme]`)
- **Mediathek/Box of Broadcasts (7.2):** wie oben + `[TV programme recording]` bzw. `Available at: <URL> [Accessed date].`
- **Interview in Rundfunk (5.15):** `Interviewee, I., Year. Title of interview (or Interview on *Programme*). Interviewed by Firstname Surname. [radio] Channel, Day Month Year, hh:mm.`
  `Ahern, B., 1999. Interview on *Morning Ireland*. Interviewed by John Boyd. [radio] RTE Radio 1, 15 February 1999, 08:30.` → im Text `(Ahern, 1999)`
- **Selbst geführtes Interview (5.15):** im Text auf den Anhang verweisen `(Appendix A)`; im Anhang: `Name. Year. Title. Interviewed by Name. [medium] Location, exact date.` + Transkript.
- **Podcast/Archivsendung (7.6):** `Broadcaster/Author, Year. Episode title, *Series title*. [podcast] Date of transmission. Available at: <URL> [Accessed date].`
- **YouTube (7.7):** `Screen name, Year. *Video title*. [video online] Available at: <URL> [Accessed date].`
- **Musik (8):** `Artist, Year. *Title*. [CD] Place: Label.` / `[download] Available at: <URL> [Accessed date].`

### Bilder und Karten
- **Bild/Foto gedruckt (7.3):** `Photographer, I., Year. *Title*. [photograph] (Collection, Place).`
- **Bild online (7.4):** `Author, Year. *Title*. [image online] Available at: <URL> [Accessed date].` Unbekannter Titel: `[Beschreibung in eckigen Klammern] n.d. [image online] …`
- **Bild aus Buch:** Buch zitieren; im Text Seitenzahl bzw. `reproduced in`.
- **Karte (7.5):** `Ordnance Survey, 2006. *Title*. Series, Sheet 106, 1:50000. Place: Publisher.`

### Berichte, Recht, Sonstiges
- **Bericht einer Organisation (5.10):** `Organisation, Year. *Title*. Place: Publisher.` (online mit `[pdf]`/`[online]` + Available at)
- **Jahresbericht (5.5):** `Company, Year. *Title, Annual report 2023-2024*. Place: Publisher.`
- **Pressemitteilung (5.16):** `Organisation, Year. *Title*. [press release] Day Month Year. Available at: <URL> [Accessed date].`
- **Konferenzbeitrag (5.9):** `Surname, I., Year. Paper title. In: Editor/Org., *Conference title*. Location, dates. Place: Publisher.`
- **Abschlussarbeit (5.11):** `Surname, I., Year. *Title*. Level (PhD/MSc). University.` (+ Available at)
- **UK-Gesetz (5.1):** `Short title Year (c.24). [online] Available at: <URL> [Accessed date].`
- **Statutory Instrument (5.2):** `Title Year. Year SI Year/Number. Place: Publisher.`
- **Command Paper/Hansard (5.3):** `Authorship, Year. *Title*. (Cm. 1234). London: TSO.`
- **Gerichtsentscheidung (5.4):** juristische Zitierweise: `Jones v Lipman [1962] 1 WLR 832.`
- **EU-Dokument (5.12):** `Council regulation (EU) 2019/1242 on …, 2019. Official Journal [online] L198, pp.202-240. Available at: <URL> [Accessed date].`
- **Norm (5.7):** `British Standards Institution, 1990. BS 5555:1990 *Title*. Milton Keynes: BSI.` (DIN analog: `Deutsches Institut für Normung, Year. DIN … *Title*. Berlin: Beuth.`)
- **Wörterbuch (5.18):** `Chambers, 2010. *Title*. Place: Publisher.` → `(Chambers, 2010)`
- **Lehrmaterial/Vorlesung (5.13):** `Lecturer, I., Year. Title, Module code Module title. ARU, unpublished.` bzw. `[online via internal VLE] Anglia Ruskin University. Available at: … [Accessed date].`
- **Datenbank-Daten (5.19):** `Mintel, 2019. *Title*. [online] Mintel. Available through: ARU Library <library.aru.ac.uk> [Accessed date].`
- **Archivmaterial (5.6), Patent (5.8), Ausstellung (5.21), religiöse Texte (5.17)** – nach dem jeweiligen Guide-Abschnitt.
- **Persönliche Kommunikation (9.3):** `Surname, I., Year. Subject. [letter/email/telephone conversation] (Personal communication, Day Month Year).`
- **Unveröffentlicht/im Druck (9.1):** `Surname, I., (in press) *Title*. Place: Publisher.`

## Deutsche und fremdsprachige Quellen

- Originaltitel exakt übernehmen (Umlaute, ß, Großschreibung deutscher Substantive bleibt), optional englische Übersetzung in eckigen Klammern dahinter: `*Resonanz* [Resonance]`. ARU: „reference in the same manner as an English language work but provide a translation“.
- Alle Strukturelemente englisch:

| Deutsch | ARU |
|---|---|
| Hrsg. | `ed.` / `eds.` |
| 2. Aufl. | `2nd ed.` |
| S. 12–15 | `pp.12-15` |
| o. J. | `n.d.` |
| o. O. / o. V. | `s.l.` / `s.n.` |
| u. a. (Autoren) | alle Namen im Verzeichnis; im Text ab 4 Autoren `et al.` |
| übers. von | `Translated from German by` |
| Zugriff am 03.12.2026 | `[Accessed 3 December 2026]` |
| Bd. 2 | `Vol. 2` |
| Sendung vom 15.03.2026, 7:15 Uhr | `15 March 2026, 07:15` |

- Ortsnamen wie im Werk (München oder Munich – einheitlich bleiben; Empfehlung: wie auf der Titelseite).
- Zeitungsnamen ausschreiben (*Frankfurter Allgemeine Zeitung*, nicht FAZ).
- Eigene Übersetzung wörtlicher Zitate kennzeichnen: `(Rosa, 2016, p.54, my translation)`.

### Deutsche Rundfunkbeispiele (Muster, Daten sind Platzhalter)
- **Deutschlandfunk-Interview, live gehört:**
  `Mustermann, M., 2026. Interview on *Interview der Woche*. Interviewed by Anna Beispiel. [radio] Deutschlandfunk, 15 March 2026, 11:05.` → `(Mustermann, 2026)`
- **Deutschlandfunk-Interview online/Audiothek:**
  `Mustermann, M., 2026. Titel des Interviews [English title]. Interviewed by Anna Beispiel. [radio] Deutschlandfunk, 15 March 2026, 07:15. Available at: <https://www.deutschlandfunk.de/…> [Accessed 3 December 2026].`
- **Interview-Transkript auf dlf.de ohne Audio:** als Webseite: `Deutschlandfunk, 2026. *Titel des Beitrags*. [online] Available at: <URL> [Accessed date].` – Interviewte Person im Text nennen.
- **Sendung ohne Einzelperson:** `*Studio 9*, 2026. [radio programme] Deutschlandfunk Kultur, 2 December 2026, 17.05. Available at: <URL> [Accessed date].`
- **Tagesschau / ZDF-Mediathek:** `*Tagesschau*, 2026. [TV programme] ARD, Das Erste, 1 December 2026, 20.00. Available at: <URL> [Accessed date].`
- **Podcast (z. B. ARD Audiothek):** `Deutschlandfunk, 2026. Folgentitel, *Podcastname*. [podcast] 4 November 2026. Available at: <URL> [Accessed date].`
- **Zeitung online:** `Mustermann, M., 2026. Titel des Artikels. *Die Zeit*, [online] 4 November. Available at: <URL> [Accessed date].`

Wenn die Website nicht abrufbar ist: Angaben (Interviewte:r, Moderator:in, Sendung, Sender, Datum, Uhrzeit, URL) beim Nutzer erfragen oder aus Suchergebnissen übernehmen und als „nicht direkt geprüft“ kennzeichnen.

## CTR-13-Modus (nur auf Wunsch)

Cite Them Right, 13th edn (Pears and Shields, 2025), aktuell an der ARU verlangt:
- `Surname, I. (Year) *Title*. 2nd edn. Publisher.` – Jahr in Klammern, **kein Verlagsort**, `edn`.
- Kapitel: `Surname, I. (Year) 'Chapter title', in I. Surname (ed.) *Book*. Publisher, pp. 44–68.`
- Artikel: `Surname, I. (Year) 'Title', *Journal*, 26(2), pp. 125–139. Available at: https://doi.org/… .` (DOI ohne Zugriffsdatum)
- Online: `Available at: URL (Accessed: 3 December 2026).` – keine `[online]`-Kennung, keine spitzen Klammern.
- Kein Datum: `no date`. Seiten mit Leerzeichen: `p. 12`, `pp. 12–15`. Sekundär: `(Turner, 2013, cited in Walker, 2021, p. 53)`. Im Text ab 4 Autoren `et al.` (ohne Komma davor).
- Webseite: `Organisation (Year) *Title*. Available at: URL (Accessed: date).`
- Radiosendung: `*Programme* (Year) Channel, Day Month. Available at: URL (Accessed: date).`
- Rundfunkinterview: `Interviewee, I. (Year) Interviewed by I. Surname. *Programme*. Channel, Day Month. Available at: URL (Accessed: date).`
- YouTube: `Poster (Year) *Title*. Day Month. Available at: URL (Accessed: date).`
- KI (privater Chat): `ChatGPT (Year) ChatGPT response to Name, Day Month.`

## Qualitätscheck vor der Ausgabe

- Punkt/Komma-Folge exakt nach Vorlage? Jahr ohne Klammern (ARU 2019)?
- Richtige Kursivierung (nur eigenständiges Werk)?
- Medienkennung + `Available at: <URL>` + `[Accessed Tag Monat Jahr]` bei Online-Quellen?
- In-Text-Zitat passt zum ersten Element der Literaturangabe (gleicher Name/Titel, gleiches Jahr inkl. a/b)?
- Keine deutschen Kürzel (S., Hrsg., Aufl., o. J.) im englischen Verzeichnis?
- Nichts erfunden; Unsicheres benannt?
