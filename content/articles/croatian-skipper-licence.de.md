---
title: "Mit einer eigenen Lernseite zur kroatischen Bootsführerprüfung B"
description: "Wie aus der Vorbereitung auf die kroatische Bootsführerprüfung B eine kostenlose Lernseite in drei Sprachen wurde, mit interaktiven Karten und Tests für ausgewählte Fachinhalte."
tags: [typescript, react, i18n, testing]
siteUrl: https://skipper.luka-engels.de/de/
---

In diesem Herbst habe ich mich auf die Prüfung für den kroatischen Bootsführerschein der Kategorie B (Voditelj brodice B kategorije) vorbereitet.

Das Lernmaterial besteht größtenteils aus Vorschriftentext. Regeln zu Lichtern, Sektoren, Seezeichen und Ausweichpflicht sind räumlich, und aus Absätzen allein konnte ich sie mir nur schwer erschließen. Statt dieselben Seiten noch einmal zu lesen, habe ich deshalb jedes Thema gelernt, indem ich es gebaut habe: eine Zeichnung für jede Regel, einen Trainer, mit dem ich die Anwendung üben konnte, eine Übungskarte für die Arbeit mit dem Stechzirkel. Wer einen Lichtertrainer baut, muss genau wissen, welche Lichter ein Schleppverband von achtern zeigt. Was ich nicht zeichnen konnte, wusste ich noch nicht.

Es hat funktioniert. Im November 2026 habe ich die mündliche Prüfung beim Hafenkapitanat vor drei Prüfern bestanden. Ich sollte einen Standort mit dem Stechzirkel aus der Karte ablesen, Tiefenangaben und die blaue und weiße Schattierung vor der Küste erklären, ein Einzelgefahrenzeichen und die Kardinalzeichen benennen, ein Fahrzeug mit gelbem Funkellicht erkennen (ein Luftkissenfahrzeug) und die Ausweichpflicht in drei Begegnungen erklären: zwei Maschinenfahrzeuge, ein Segelfahrzeug und ein Maschinenfahrzeug, ein Fischereifahrzeug und ein Segelfahrzeug. Jede dieser Situationen hatte ich mindestens einmal gezeichnet.

Was mir geholfen hat, soll auch den Nächsten helfen. Deshalb habe ich die Lernhilfe für alle geöffnet. Sie ist kostenlos, auf Kroatisch, Englisch und Deutsch, ohne Konto und ohne Tracking.

> **Die Seite ist online unter [skipper.luka-engels.de](https://skipper.luka-engels.de/de/).** Öffnen Sie sie auf Deutsch, [Kroatisch](https://skipper.luka-engels.de/hr/) oder [Englisch](https://skipper.luka-engels.de/) und fangen Sie an zu lernen. Der Quellcode liegt auf [GitHub](https://github.com/srnux/skipper-b).

Die Seite ist eine unabhängige Lernhilfe, kein offizielles Prüfungsmaterial. Die beschriebenen Fragen stammen aus meiner Prüfung und sind kein verbindlicher Fragenkatalog. Erkundigen Sie sich beim zuständigen Hafenkapitanat nach den aktuellen Prüfungsanforderungen und dem Geltungsbereich des Scheins.

## Was die Seite bietet

Sechzehn Themen auf zehn Seiten, von den Teilen eines Boots bis zu den Winden der Adria. Jede Regel bekommt ein Bild, und jedes Bild bekommt einen Satz. Die wichtigsten Teile sind interaktiv:

| Komponente              | Was Sie damit machen                                                                                              |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Szenarientrainer         | Neun Kollisionssituationen. Klicken Sie die Boote in der Reihenfolge an, in der sie fahren. Ein falscher Klick erklärt, warum. |
| Lichtertrainer          | Ein Fahrzeug bei Nacht, von vorn, von achtern oder von der Seite. Bestimmen Sie, was es ist und wer ausweicht. Dazu ein Tagmodus mit Signalkörpern. |
| Feuerkennungs-Simulator          | Zwölf Feuerkennungen als helle und dunkle Streifen, dazu eine Lampe, die jede davon in Echtzeit blinkt.          |
| Tonnenkarten            | Zehn Arten von Seezeichen aus dem Betonnungssystem der Region A, aus Farbbändern und Toppzeichen gezeichnet. |
| Kursumrechnung          | Rechtweisend Nord, missweisend Nord und Kompassnord live aus Ihren Zahlen gezeichnet, mit jedem Rechenschritt daneben.    |
| Kartenarbeitsplatz      | Vier Übungskarten mit Verschieben und Zoom. Standorte ablesen und eintragen, Kurs und Distanz, Standort aus zwei Peilungen, Koppelort, und Aufgaben, die Ihre Antwort prüfen. |
| Quiz                    | 49 Fragen mit einer Erklärung nach jeder Antwort.                                                                 |

Der Fortschritt ist ein Knopf „als gelernt markieren“ pro Thema, gespeichert im Browser und nirgends sonst. Themen, die in meiner Prüfung vorkamen, tragen ein Abzeichen.

## Von der Lernhilfe zur öffentlichen Website

Während ich gelernt habe, war das Ganze eine einzige Datei in HyperText Markup Language (HTML) mit rund 1.950 Zeilen, die in einem einzigen Gespräch Thema für Thema gewachsen ist, während ich den Stoff durchgearbeitet habe. Für mich hat sie ihren Zweck erfüllt, aber ihre Struktur war das, was die jeweils nächste Frage gebraucht hatte, und sie war einsprachig.

Um sie mit anderen Lernenden zu teilen, habe ich statt eines Prompts einen Übergabeordner geschrieben:

| Datei                | Inhalt                                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------------------- |
| `SPEC.md`            | Zielgruppe, die 16 Themen, jede interaktive Komponente mit den Funktionen des Prototyps, die sie umsetzen, Datenmodelle, Abnahmekriterien |
| `DOMAIN_RULES.md`    | Fakten, die gegen Quellen geprüft oder beim Review korrigiert wurden. „Regressions here are content bugs.“ |
| `OPEN_QUESTIONS.md`  | Entscheidungen, die nur ich treffen konnte: Domain, URL-Schema, Seitenaufteilung, wer die Übersetzungen prüft |
| `glossary.json`      | Nautische Begriffe auf Kroatisch, Englisch und Deutsch, die unsicheren markiert                        |
| `KICKOFF.md`         | Der erste Prompt für Claude Code: diese Dateien lesen, die offenen Fragen stellen, dann in sieben Schritten arbeiten und nach jedem für ein Review anhalten |

Die sieben Schritte waren: offene Fragen klären, das Layout planen, das Gerüst mit einem fertigen Thema auf Kroatisch aufsetzen, die übrigen Themen portieren, den Kartengenerator und den Kartenarbeitsplatz portieren, Englisch und Deutsch ergänzen, dann Rechtstexte, Sitemap und ein Durchgang für Barrierefreiheit. Der erste Commit kam am 30. November, live ging die Seite am 3. Dezember.

Der Prototyp blieb als Referenz für Inhalt und Verhalten im Repository, bis jedes Thema portiert war. Die Spezifikation sagt es deutlich: Inhalt, Interaktionen und Korrekturen werden übernommen, die Struktur nicht.

## Fakten, die einmal falsch waren

Die wertvollste Datei der Übergabe ist `DOMAIN_RULES.md`, denn der Prototyp hatte Fehler, und ich habe sie beim Lernen gefunden. Drei Beispiele:

- Ein **Segelfahrzeug unter Motor** zeigte zuerst ein einzelnes weißes Licht. Unter Motor gilt es nach den Kollisionsverhütungsregeln als Maschinenfahrzeug. Im Beispiel fehlten die entsprechenden Lichter und bei Tag ein Kegel mit der Spitze nach unten. Welche Lichter genau erforderlich sind, hängt auch von der Größe des Fahrzeugs ab.
- Beim **Anlegen mit Mooringleine** wurde die Leine zuerst am Bug mit dem Bootshaken aufgenommen und vor den Heckleinen dichtgeholt. Für den Liegeplatz mit dem Heck zum Kai in dieser Übung war folgende Reihenfolge vorgesehen: zuerst die Heckleinen, lose, dann die Leitleine vom Kai, außen an den Fendern vorbei nach vorn zur Bugklampe, und erst dann die Heckleinen dichtholen.
- Das **kurshaltepflichtige Fahrzeug** darf nicht einfach eine Kollision abwarten, wenn das ausweichpflichtige Fahrzeug nicht handelt. Der Prototyp musste berücksichtigen, dass es handeln muss, sobald das andere Fahrzeug allein den Zusammenstoß nicht mehr verhindern kann. Ein Manöver für eine bestimmte Kreuzungssituation ist keine allgemeine Anweisung, immer nach Steuerbord oder niemals nach Backbord zu drehen. Maßgeblich sind die Regeln 17 und 34 der [internationalen Kollisionsverhütungsregeln](https://www.navcen.uscg.gov/sites/default/files/pdf/navRules/navrules.pdf).

Eine Korrektur, die in einem Kommentar oder einem Prompt steht, überlebt genau so lange, bis jemand den Absatz neu schreibt. Deshalb gilt im Repository: Ein Test, der eine Tatsache festhält, schlägt einen Kommentar. Der folgende Ausschnitt prüft ausgewählte Zahlen und die Anzahl der Anlegeschritte im Text jeder Sprache:

```ts
describe.each(Object.entries(dictionaries))('domain facts in %s', (_lang, m) => {
  it('emergency channels and numbers', () => {
    has(m.safety.numbers.items.join(' '), 16, 70, 195, 112);
  });

  it('anchoring scope and the Mediterranean mooring order', () => {
    has(m.seamanship.anchoring.chain, 3, 5);
    has(m.seamanship.anchoring.rope, 5, 7);
    expect(m.seamanship.mooring.steps).toHaveLength(5);
  });
});
```

Das sind Regressionstests, kein Beweis für eine fachlich richtige Erklärung. Die erwarteten Zahlen zu finden, bestätigt nicht ihre Bedeutung. Fünf Schritte zu zählen, bestätigt nicht deren Reihenfolge. Die Anlegeanleitung muss deshalb weiterhin inhaltlich geprüft werden.

Weitere Prüfungen betreffen die Daten: Lichtsektoren von 225, 112,5 und 135 Grad, die Toppzeichen der Kardinalzeichen, die Geschwindigkeitsgrenzen bei 150 und 300 Metern vor der Küste. Diese Tests können Änderungen an den geprüften Werten erkennen. Sie können nicht feststellen, ob die zugrunde liegende Regel richtig oder noch aktuell ist.

## Reproduzierbare Übungskarten

Damit die Übungen reproduzierbar und unabhängig von Kartenlizenzen bleiben, nutzt die Seite vier eigens gezeichnete Übungskarten: erfundene Inseln, Tiefenangaben, Feuer, Tonnen, ein Seekabel, eine Leitlinie, eine Kompassrose mit Missweisung. Diese fiktiven Karten dienen dem Lernen, nicht der Navigation. Das Titelbild dieses Artikels ist ein Ausschnitt aus einer davon.

Im Prototyp zeichneten Python-Skripte diese Karten und setzten Küstenlinien und Tiefenangaben mit Pythons Zufallsgenerator mit festem Startwert. Das neue Repository führt kein Python aus, also wurde der Generator nach TypeScript portiert. Der Haken: Ein Port mit einem anderen Zufallsgenerator zeichnet andere Inseln, und jede Kartenaufgabe, jeder Ausschnitt im Theorietext und jede georeferenzierte Feuerposition hängt davon ab, wo die Dinge liegen.

Deshalb enthält der Port `PyRandom`, eine Nachbildung von CPythons `random.Random`: den Mersenne Twister mit Pythons Initialisierung und `random()` aus zwei 32-Bit-Werten, so wie CPython es macht. Dieselben Startwerte ergeben dieselben Inseln, Feuerpositionen und Tiefenangaben. Die Tiefenlinien, die die Python-Version mit shapely durch Puffern der Landflächen erzeugte, entstehen mit `clipper-lib` durch Polygon-Offsetting. Ein Test prüft, dass die vom Generator geschriebenen Karten und die Georeferenzdaten des Kartenarbeitsplatzes übereinstimmen, damit sich keine Karte von den Aufgaben entfernt, die auf ihr gestellt werden.

Die Beschriftungen kommen aus den Wörterbüchern, also bekommt jede Sprache eigene Kartendateien, mit den Tiefenangaben an denselben Stellen.

## Drei Sprachen, zwei Schreibweisen

Kroatisch ist die Quelle. Englisch und Deutsch wurden mit Hilfe des Glossars daraus übersetzt, und jeder Begriff, bei dem die Übersetzung unsicher war, trägt in der Zeile darüber einen Kommentar `// REVIEW(<lang>)`. Es waren rund neunzig. `pnpm review` listet sie auf, ich bestätige oder korrigiere jeden, und der Kommentar verschwindet. Stillschweigend raten war nicht erlaubt.

Schwieriger ist, dass kroatische Karten eine eigene Schreibweise für Feuerkennungen haben. Das Feuer des Süd-Kardinalzeichens heißt auf einer kroatischen Karte `B K Bl (6) + D Bl 15s` und auf einer internationalen `Q(6)+LFl 15s`. Wer die kroatischen Seiten liest, braucht die erste, alle anderen die zweite.

Die Daten speichern nur die kroatische Form. Ein Parser macht daraus eine Struktur, und zwei Formatierer schreiben sie wieder aus:

| Kroatische Schreibweise | Internationale Schreibweise | Bedeutung                                                    |
| ----------------------- | --------------------------- | ------------------------------------------------------------ |
| `B K Bl (6) + D Bl 15s` | `Q(6)+LFl 15s`              | Süd-Kardinalzeichen: sechs schnelle Blitze und ein langer Blitz |
| `BC Bl 4s 18m 8/5M`     | `Fl WR 4s 18m 8/5M`         | Sektorenfeuer, weiß und rot                                  |
| `Pm Bl Ž/P 3s`          | `Al.Fl YBu 3s`              | Notfall-Wracktonne, gelb und blau im Wechsel                 |

Dieselbe Struktur steuert die hellen und dunklen Streifen, die blinkende Lampe und eine Beschreibung in Worten. Ein Test parst jede formatierte kroatische Zeichenkette erneut und prüft, dass dieselbe Struktur herauskommt, damit die Schreibweise zwischen Karte, Tabelle und Simulator nicht auseinanderläuft.

Alle drei Sprachen sind gegen eine gemeinsame `Messages`-Schnittstelle typisiert, also lässt ein fehlender Schlüssel in irgendeiner Sprache die Typprüfung scheitern.

## Lesbar ohne JavaScript

Die Lernseite nutzt React 19, Vite und Tailwind, vorgerendert, sodass jede Seite in jeder Sprache vollständiges HTML ist, bevor ein Skript läuft. Eine Suchmaschine, ein Screenreader oder jemand mit schlechtem Netz am Kai bekommt den ganzen Text. Interaktive Teile rendern zuerst eine lesbare statische Fassung und werden nach der Hydration erweitert. Die Tonnenkarten zeigen Zeichnung und Beschreibung nebeneinander, bis JavaScript übernimmt.

Vorrendern bringt eigene Regeln mit. Kein `window` und kein `localStorage` beim Rendern. Ein- und ausblendbare Inhalte bleiben im Document Object Model (DOM) und erhalten im eingeklappten Zustand die Klasse `hidden`. Im HTML vorhanden zu sein, macht versteckte Inhalte noch nicht für Screenreader zugänglich. Die statische Ansicht muss deshalb die relevanten Inhalte bereits anzeigen. Kein `Math.random()` und kein `Date` beim Rendern, und IDs in Scalable Vector Graphics (SVG) müssen deterministisch sein. Die eine Stelle, an der das Datum zählt, ist die Missweisung, die eine Karte für ein Basisjahr mit jährlicher Änderung angibt: Das Vorrendern nimmt das Jahr des Builds, und die Seite wechselt nach der Hydration auf das Jahr des Besuchers.

Zur Laufzeit gibt es keine Anfragen an andere Server, und die Schriften liegen auf der Seite selbst. Die berichteten Lighthouse-Messungen im Mobilmodus ergaben 100 für Barrierefreiheit, Best Practices und Suchmaschinenoptimierung und je nach Seite 92 bis 98 für Performance. Diese Werte ersetzen keine manuelle Prüfung der Barrierefreiheit. Ein Build-Test prüft außerdem auf übersprungene Überschriftenebenen.

## Meine Schreibregeln, genauso durchgesetzt

Für alles, was ich veröffentliche, gelten ein paar Schreibregeln: keine Semikolons, keine Gedankenstriche im Fließtext, und jede Abkürzung wird beim ersten Vorkommen ausgeschrieben. Auf einer Seite, deren Produkt der Inhalt ist, werden auch einige dieser Regeln getestet. `editorial.test.ts` geht jede Zeichenkette in jedem Wörterbuch durch und schlägt bei einem Semikolon, einem Halbgeviert- oder Geviertstrich, einer leeren Zeichenkette oder einem doppelten Leerzeichen fehl.

Das ist das Muster des ganzen Projekts, dasselbe wie in [Fehler in KI-Workflows mit ausführbaren Playbooks abfangen](/de/writing/gates-not-prompts/): Was zählt, gehört in eine Prüfung, die läuft, nicht in einen Satz, der darum bittet.

## So lässt sich damit lernen

Wenn Sie sich auf die Prüfung der Kategorie B vorbereiten, öffnen Sie [skipper.luka-engels.de](https://skipper.luka-engels.de/de/) und beginnen Sie mit dem Lernplan auf der Startseite. Nehmen Sie sich besonders Zeit für Kollisionsverhütung, Lichtern und Betonnung. Die haben den Großteil meiner mündlichen Prüfung ausgemacht. Üben Sie am Kartenarbeitsplatz Standorte, Kurse und Distanzen. Arbeiten Sie anschließend auch mit einer gedruckten Karte und einem Stechzirkel.

Wenn Sie einen Fehler finden, [eröffnen Sie ein Issue](https://github.com/srnux/skipper-b/issues). Die Datei mit den Domänenregeln gibt es, weil ein Leser des Prototyps, ich selbst, immer wieder welche gefunden hat.
