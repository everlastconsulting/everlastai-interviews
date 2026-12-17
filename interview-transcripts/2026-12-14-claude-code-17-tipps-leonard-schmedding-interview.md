# Claude Code 17 Tipps × Leonard Schmedding Interview

Leonard Schmedding · Solo-Video, Gründer von [Everlast AI](https://www.kiberatung.de/) · [@everlastai](https://www.youtube.com/@everlastai) · 2026-12-14 · 20 Min · Deutsch · [YouTube](https://www.youtube.com/watch?v=AZ26UDqISdE)

In diesem Solo-Video verdichtet [Leonard Schmedding](https://www.linkedin.com/in/leonard-martin-schmedding-415bba1a4/), Gründer von [Everlast AI](https://www.kiberatung.de/), über 10.000 Stunden Teampraxis mit [Claude Code](https://www.anthropic.com/claude-code) von [Anthropic](https://www.anthropic.com/) auf 17 konkrete Tipps. Es geht um die Reihenfolge Terminal vor Desktop-App vor Web-App, einen Upgrade-Hack zwischen Max- und Ultra-Plan, den Auto-Mode, Workspace-Struktur und globale Regeln in der `CLAUDE.md` sowie die Unabhängigkeit von einzelnen Anbietern, weil derselbe Ordner auch mit [Codex](https://openai.com/codex/) oder [Gemini](https://gemini.google.com/) funktioniert. Leonard rät zu einer [SQL](https://de.wikipedia.org/wiki/SQL)-Datenbank wie [PostgreSQL](https://www.postgresql.org/) statt eines Second Brain in [Obsidian](https://obsidian.md/), zu versionierten Docs statt der eingebauten Memory und zur Tool-Reihenfolge CLI vor API vor [MCP](https://modelcontextprotocol.io/). Er zitiert [Boris Cherny](https://x.com/bcherny) zum Planmodus, [Garry Tan](https://en.wikipedia.org/wiki/Garry_Tan) von [Y Combinator](https://www.ycombinator.com/) zu „Thin harness, fat skills" und [Marcus Hutter](https://de.wikipedia.org/wiki/Marcus_Hutter), dessen Modell [AIXI](https://en.wikipedia.org/wiki/AIXI) auf [Ockhams Rasiermesser](https://de.wikipedia.org/wiki/Ockhams_Rasiermesser) aufbaut. Weitere Themen sind Browser-Automatisierung mit [SeleniumBase](https://github.com/seleniumbase/SeleniumBase) und [Browser Use](https://browser-use.com/), Claude Mods, die Langzeit-Messungen von [METR](https://metr.org/), parallele Sessions und Subagents, Hooks mit Exit Code 2 als Sicherheitsnetz und die Arbeit mit [Git](https://de.wikipedia.org/wiki/Git).

## Timestamps

- [00:00](https://www.youtube.com/watch?v=AZ26UDqISdE&t=0s) – Claude lernen 2027
- [01:10](https://www.youtube.com/watch?v=AZ26UDqISdE&t=70s) – Tipp #1
- [02:20](https://www.youtube.com/watch?v=AZ26UDqISdE&t=140s) – Tipp #2
- [03:23](https://www.youtube.com/watch?v=AZ26UDqISdE&t=203s) – Tipp #3
- [04:30](https://www.youtube.com/watch?v=AZ26UDqISdE&t=270s) – Tipp #4
- [05:52](https://www.youtube.com/watch?v=AZ26UDqISdE&t=352s) – Tipp #5
- [07:04](https://www.youtube.com/watch?v=AZ26UDqISdE&t=424s) – Tipp #6
- [08:19](https://www.youtube.com/watch?v=AZ26UDqISdE&t=499s) – Tipp #7
- [09:17](https://www.youtube.com/watch?v=AZ26UDqISdE&t=557s) – Tipp #8
- [10:11](https://www.youtube.com/watch?v=AZ26UDqISdE&t=611s) – Tipp #9
- [11:26](https://www.youtube.com/watch?v=AZ26UDqISdE&t=686s) – Tipp #10
- [12:34](https://www.youtube.com/watch?v=AZ26UDqISdE&t=754s) – Tipp #11
- [13:53](https://www.youtube.com/watch?v=AZ26UDqISdE&t=833s) – Tipp #12
- [14:56](https://www.youtube.com/watch?v=AZ26UDqISdE&t=896s) – Tipp #13
- [15:44](https://www.youtube.com/watch?v=AZ26UDqISdE&t=944s) – Tipp #14
- [16:30](https://www.youtube.com/watch?v=AZ26UDqISdE&t=990s) – Tipp #15
- [17:30](https://www.youtube.com/watch?v=AZ26UDqISdE&t=1050s) – Tipp #16
- [18:42](https://www.youtube.com/watch?v=AZ26UDqISdE&t=1122s) – Tipp #17
- [19:09](https://www.youtube.com/watch?v=AZ26UDqISdE&t=1149s) – So geht's weiter

## Transcript

### 00:00 – Claude lernen 2027

**Leonard Schmedding**

(…) mittlerweile KI, und jeder Fünfte davon arbeitet bereits mit [Claude](https://www.anthropic.com/claude), während es letztes Jahr gerade einmal 3 % waren. Claude im Browser zu öffnen, ein paar Fragen zu stellen und den Tab danach wieder zu schließen, ist also längst nichts Besonderes mehr. Und ehrlich gesagt: Wenn du so arbeitest, dann kannst du dieses Video hier direkt wieder schließen, denn für eine teure Version von [Google](https://www.google.com/) brauchst du keine 20 Minuten Erklärung.

Falls du aber jeden Monat den vollen Preis zahlst und dabei das Gefühl hast, da muss doch deutlich mehr gehen, dann liegst du richtig. Denn die meisten Nutzer verwenden nur einen Bruchteil von dem, wofür sie eigentlich zahlen. Und das ist nicht mal deine Schuld, denn es gibt Hunderte Funktionen von Claude. Jede Woche wird dir ein neues Modell oder ein heiliger Gral versprochen, und es ist als normaler Mensch schlicht nicht möglich, da den Überblick zu behalten.

Auch ich habe am Anfang viele Fehler gemacht und lange gebraucht, um alles wirklich zu durchdringen. Doch mittlerweile arbeiten mein Team und ich seit über einem Jahr täglich mit [Claude Code](https://www.anthropic.com/claude-code), was selbst konservativ gerechnet über 10.000 Stunden Praxis ergibt. Und genau dieses Wissen habe ich dir auf 17 konkrete Tipps verdichtet, die du nur noch kopieren musst.

### 01:10 – Tipp #1

**Leonard Schmedding**

Also, Nummer eins ist: Hör auf, Claude im Browser zu verwenden, und merk dir folgende einfache Reihenfolge: Terminal vor Desktop-App vor Web-App.

Die meisten sagen dir: Lade dir einfach die Desktop-App von Claude herunter, leg dir Memories mit allen Informationen über dich an, und schon bist du gut aufgestellt. Und ja, das ist deutlich besser als der Browser, weil Claude dort endlich Zugriff auf deine Dateien hat. Doch auch sie haben eine wichtige Sache nicht verstanden.

Erstens ist das Dümmste, was du machen kannst, dich von einem einzigen Anbieter wie [Anthropic](https://www.anthropic.com/) abhängig zu machen. Und genau das tust du, wenn dein ganzes Wissen in den Memories einer App steckt. Und zweitens fehlen dir dort essenzielle Funktionen, die dich zehnmal produktiver machen als selbst die meisten KI-Gurus da draußen. Automatisierungen, bei denen Claude-Chatfenster im Hintergrund für dich arbeiten, gibt es zum Beispiel genauso ausschließlich im Terminal wie die Agent-Teams, bei denen mehrere Claude-Sessions gemeinsam an einem Projekt arbeiten.

Installiert ist Claude Code dabei mit einem einzigen Befehl. Danach tippst du einfach `claude` ein und schreibst dieselben Sätze wie vorher im Chat. Das war's.

### 02:20 – Tipp #2

**Leonard Schmedding**

Tipp Nummer zwei ist ein Kosten-Hack, der wahrscheinlich nicht mehr lange funktionieren wird. Grundsätzlich gilt: Du kannst dein Geld aktuell kaum besser investieren als in die 18, 90 oder 180 Euro im Monat für ein Claude-Abo. Denn bei voll ausgereiztem Limit bekommst du Tokens im API-Wert des rund 35-Fachen, beim Max-Plan also über 3.000 Euro, beim Ultra-Plan über 6.000 Euro im Monat, Minimum. Das ist pro Euro etwa zwei- bis dreimal so viel wie bei [ChatGPT](https://chatgpt.com/) und [Codex](https://openai.com/codex/), und allein durch die Arbeitszeit, die du damit sparst, holst du dieses Geld doppelt und dreifach wieder rein.

Der Hack ist jetzt für alle, die gleich in den sechsten Gang hochschalten wollen: Du startest mit dem Max-Plan, arbeitest dein Wochenlimit komplett leer und machst erst dann das Upgrade auf Ultra. Denn nach einem Upgrade startet deine Nutzung frisch mit dem neuen Limit, sodass du in dieser einen Woche einmalig das rund Anderthalbfache des Ultra-Limits zur Verfügung hast. Abgerechnet wird nur die Differenz, den Rest deines Max-Monats bekommst du anteilig gutgeschrieben.

### 03:23 – Tipp #3

**Leonard Schmedding**

Tipp Nummer drei: Nutze bitte den Auto-Mode, anstatt jeden Befehl manuell freizugeben. Ich bin immer wieder schockiert, wie viele ihre Zeit damit verbringen, Rückfragen von Claude zu genehmigen und permanent Befehle freizugeben. Im Auto-Mode prüft ein zweites Modell jeden Befehl, bevor er ausgeführt wird, lässt das Unbedenkliche einfach durch und stoppt nur das, was sich nicht mehr rückgängig machen lässt. Und das deutlich zuverlässiger als wir Menschen: In einer Studie von Anthropic hat er 89 % der gefährlichen Befehle blockiert, während die Menschen beim manuellen Freigeben gerade einmal 14 % davon bemerkt haben.

Doch richtig gut wird er erst, wenn du ihm in deinen globalen Settings in ganz normaler Sprache beschreibst, welchen Ordnern, Repos und Domains er vertrauen darf, und zusätzlich Verbotsregeln für alles anlegst, was niemals passieren darf. Denn diese greifen, noch bevor der Auto-Mode überhaupt prüft.

[Lydia Hallie](https://x.com/lydiahallie) aus dem Claude-Code-Team von Anthropic hat dafür eine einfache Testfrage: Wenn Claude das einmal falsch macht, kann ich es zurücknehmen? Zum Beispiel beim Mailversand. Leg fest, dass Claude dir in [Gmail](https://mail.google.com/) oder [Outlook](https://outlook.com/) Entwürfe schreiben, aber keine einzige Mail selbst abschicken darf.

### 04:30 – Tipp #4

**Leonard Schmedding**

Workspace über alles. Dein Workspace ist einfach der Ordner, in dem Claude arbeitet, und er wird häufig unterschätzt. Manche starten Claude irgendwo, andere wissen gar nicht, wo Claude auf ihrem Rechner eigentlich lebt. Dabei ist die richtige Ordnerstruktur der größte Hebel für signifikant bessere Ergebnisse.

Nehmen wir mal das Beispiel eines Workspaces, wie ich ihn auch unseren Agentic-Marketing-Teilnehmern zeige. Ganz oben liegt eine Datei, die Claude die Rolle des Head of Marketing gibt. Darunter ein Ordner mit den Stammdaten des Unternehmens, einer für die Strategie mit Positionierung, Brand Identity und Zielen, einer je Produkt mit Angebot, Zielgruppe und Wettbewerb, einer für Kanäle samt allem, was dort gelernt wurde, ein Ordner je Projekt und eine Pipeline, in der jeder Beitrag von der Idee über Entwurf und Freigabe bis zur Veröffentlichung wandert. Dazu kommt ein Team aus spezialisierten Agenten, vom Copywriter über den Grafikdesigner bis zum Videocutter, die alle in denselben Ordnern arbeiten.

Der Vorteil hierbei ist: Jede neue Session weiß vom ersten Satz an, wo sie ist, was der Kontext zu dir und deiner Person ist und was sie zu tun hat, ohne dass du irgendetwas prompten oder erklären musst. Gleichzeitig macht dich das ironischerweise auch unabhängig von Claude, weil du im selben Ordner genauso Codex oder [Gemini](https://gemini.google.com/) starten kannst. Und wenn du deine Regeln in eine eigene `.md`-Datei schreibst, die deine `CLAUDE.md` nur noch importiert, lesen alle Tools immer dieselben Anweisungen.

### 05:52 – Tipp #5

**Leonard Schmedding**

Fünftens: Definiere einmal global deine Workspace-Regeln. Wenn dein lokaler Workspace dein Schreibtisch ist, dann sind die globalen Regeln die Hausordnung des ganzen Büros, die in jedem Raum gilt. Und sie liegen in einer einzigen Datei, nämlich der `CLAUDE.md` im globalen `.claude`-Ordner deines Benutzerverzeichnisses.

Bei mir stehen zum Beispiel solche Dinge drin wie: Umlaute immer ausschreiben, keine Gedankenstriche verwenden, immer erst die Docs prüfen und für Subagents Sonnet statt Opus nehmen. Wenn Claude nämlich für dich recherchiert, schickt er oft Subagents los, also Helfer, die Dutzende Quellen lesen und nur eine Zusammenfassung zurückmelden. Und ohne Regel laufen diese auf demselben Modell wie dein Chat, also meist Opus oder Fable, obwohl für reines Lesen Sonnet oder sogar Haiku völlig ausreichen. Für dieses Video hat Claude zum Beispiel fast eine halbe Million Tokens recherchiert, und mit Sonnet kostet das nur halb so viel Limit wie mit Opus, für das gleiche Ergebnis.

Schreib dort nur rein, was Claude nicht selbst sehen kann, und spar dir Großbuchstaben und Ausrufezeichen. Denn Zeilen wie „WICHTIG" oder „NIEMALS" bringen die aktuellen Modelle eher vom Kurs ab und führen am Ende zu schlechteren Ergebnissen.

### 07:04 – Tipp #6

**Leonard Schmedding**

Tipp Nummer sechs: Lass dir immer erst Optionen geben, bevor Claude drauflosbaut. Und dafür brauchst du nicht einmal den Planmodus. Selbst [Boris Cherny](https://x.com/bcherny), der Erfinder von Claude Code, sagt inzwischen, dass der Planmodus nützlich war und es heute nicht mehr ist. Und auch ich brauche ihn seit Monaten nicht mehr wirklich.

Der Grund ist einfach: Solange Anthropic die Abos massiv subventioniert, liegt es meiner Meinung nach in der Natur der Sache, dass die Modelle immer versuchen, den für sie einfachsten Weg zu gehen. Laut Anthropic selbst liest Claude eine Anfrage eher vorsichtig und baut das Kleinste, was sie gerade noch erfüllt.

Konkretes Beispiel: Du bittest Claude um ein Dashboard für deine Umsätze, und Claude baut dir eine hübsche HTML-Seite mit fest eingetippten Zahlen, obwohl es genauso gut direkt an deine Datenbank hätte gehen können, sodass sich das Dashboard jeden Morgen selbst aktualisiert. Und weil Claude einfach drauflos arbeitet, merkst du oft gar nicht, dass es einen besseren Weg gegeben hätte, und drehst endlose Schleifen, die nur Tokens verbraten.

Deswegen schreibst du in deine `CLAUDE.md` die folgende Regel: Bei neuen Features und Projekten immer erst alle Optionen mit Vor- und Nachteilen gegenüberstellen und erst nach meiner Entscheidung mit dem Bauen beginnen.

### 08:19 – Tipp #7

**Leonard Schmedding**

Tipp Nummer sieben: Nutze eine [SQL](https://de.wikipedia.org/wiki/SQL)-Datenbank statt eines Second Brain. Second Brains werden dir seit dem Frühjahr als das Nonplusultra verkauft. Das sind meist Tausende Markdown-Dateien oder [Obsidian](https://obsidian.md/)-Vaults mit einem [Knowledge Graph](https://de.wikipedia.org/wiki/Knowledge_Graph) drüber, was super schön aussieht, in der Praxis aber kaum etwas bringt. Sobald der Vault wächst, kostet er Zeit und Tokens und macht deine Agents schlechter, weil Claude bei jeder Frage erst durch Hunderte Dateien suchen muss, die sich teilweise widersprechen oder längst veraltet sind. Mit so einer Grundlage bringt dir auch ein drittes, viertes oder fünftes Gehirn nichts.

Der bessere Weg, vor allem im Geschäftskontext, ist eine ganz normale SQL-Datenbank wie [Postgres](https://www.postgresql.org/), in der alle Daten in sauberen Tabellen liegen, sodass Claude mit einer einzigen präzisen Abfrage genau die Zeilen bekommt, die er braucht. Der Agent sieht also fünf Zeilen statt 10.000. Falls dich dazu übrigens ein eigenes Video interessiert, lass es mich super gerne mal in den Kommentaren wissen.

### 09:17 – Tipp #8

**Leonard Schmedding**

Tipp Nummer acht: Nutze Docs statt Memory. Die eingebaute Memory hat drei Haken. Sie liegt nur lokal auf deinem Rechner, sodass weder dein Team noch eine Cloud-Session sie zu sehen bekommt. Claude lädt davon zum Start nur die ersten 200 Zeilen. Und was dort landet, entscheidet Claude, ohne dass du es mitbekommst.

Deshalb habe ich sie komplett abgeschafft und schreibe jede Erkenntnis, jeden Bugfix und jede neue Regel stattdessen in Dokumente: eine kurze Regel in die `CLAUDE.md` des Projekts und alles Ausführliche in einen eigenen Ordner mit Docs, die im Repo versioniert sind und die damit jeder Kollege und jede künftige Session genauso sieht wie du.

Der Unterschied zum Second Brain ist hier: Docs sind wenige gepflegte Dateien, in die nur kommt, was Claude nicht selbst aus deinem Code oder deinen Dateien ablesen kann. Denn jede Zeile darin kostet bei jeder Aufgabe ein wenig von Claudes Aufmerksamkeit.

### 10:11 – Tipp #9

**Leonard Schmedding**

Tipp Nummer neun: Gib Claude den richtigen Zugriff auf Tools, und zwar in dieser Reihenfolge: CLI vor API vor [MCP](https://modelcontextprotocol.io/). Laut Anthropic ist eine vorhandene Kommandozeile meist der einfachste Zugang und MCP erst die Lösung für Systeme ohne eine. Claude fragt ein Kommandozeilen-Tool einfach mit `--help` nach seinen Befehlen und lädt nur, was er gerade braucht, während MCP-Server lange ihre komplette Werkzeugliste in jede Session gekippt haben. Bei fünf Servern laut Anthropic rund 55.000 Tokens, bevor du überhaupt die erste Frage gestellt hast.

Das ist inzwischen besser geworden. Doch entscheidend ist: Mit Claude baust du dir so ein Tool mit ein paar wenigen Prompts einfach selbst. Ich habe inzwischen über 30 davon, etwa für [Trello](https://trello.com/), also fürs Projektmanagement, für das Personalsystem, für [Zoom](https://zoom.us/) oder sogar für [Pizza Hut](https://www.pizzahut.de/). Und jedes davon funktioniert genauso auch mit Codex und mit jedem anderen Agenten.

Pizza Hut hat zum Beispiel keine offizielle API. Also hat Claude die interne API der Webseite ausgelesen und daraus ein [Python](https://www.python.org/)-Tool gebaut, das Filialen und Angebote abruft und Bestellungen erst mit dem Zusatz `submit` wirklich abschickt. Darüber liegt ein Skill mit meiner Stammbestellung, sodass ich nur „wie immer" sage und Claude mir den fertigen Warenkorb zeigt und nach meinem Okay bestellt.

### 11:26 – Tipp #10

**Leonard Schmedding**

Zehntens, und das siehst du hier: Alles ist ein Skill. Ein Skill ist nichts anderes als ein Ordner mit einer Anleitung, die Claude erst dann liest, wenn die Aufgabe danach verlangt, während es bis dahin nur den Namen und eine Beschreibung in einem Satz kennt, was pro Skill kaum Kontext kostet.

Meine Faustregel lautet: Alles, was du Claude zum zweiten Mal erklärst, wie in dem Beispiel von vorhin, wird ein Skill. Ob es die Art ist, wie wir Angebote schreiben, Mails beantworten, oder auch dieses Video hier, das mit einem Skill voller Stilregeln entstanden ist.

[Garry Tan](https://en.wikipedia.org/wiki/Garry_Tan), der Chef von [Y Combinator](https://www.ycombinator.com/), hat es mal gut auf den Punkt gebracht: „Thin harness, fat skills." Heißt: lieber wenige große, sauber geordnete Skills als 100 kleine, bei denen Claude jedes Mal raten muss, welcher gerade passt.

Der wichtigste ist der Debrief-Skill. Am Ende jeder Session schaut Claude zurück, was schiefgelaufen ist, was ich korrigieren musste und was neu dazugekommen ist, und schreibt genau das in die passenden Docs und Skills zurück, sodass jede Session ein kleines bisschen besser wird als die davor. Formuliere die Anweisung verbindlich, denn als Bitte überspringt Claude das Zurückschreiben gerne mal.

### 12:34 – Tipp #11

**Leonard Schmedding**

Tipp Nummer elf: Nutze Browser Use, also lass Claude selbst im Browser arbeiten, und zwar überall dort, wo es kein Tool und keine Schnittstelle gibt, etwa bei Portalen, Formularen oder Seiten hinter einem Login.

Dafür gibt es zwei Wege. Für Einsteiger ist das die [Chrome](https://www.google.com/chrome/)-Erweiterung von Claude, die du mit dem Zusatz `--chrome` startest und mit der Claude deinen echten Chrome samt deiner Logins bedient, Formulare ausfüllt oder Daten aus Portalen ohne Schnittstelle zieht. Der Haken dabei ist, dass Claude in deinem sichtbaren Browser herumklickt, während du eigentlich weiterarbeiten willst. Weshalb ich auf zwei kostenlose Open-Source-Tools setze: [SeleniumBase](https://github.com/seleniumbase/SeleniumBase), mit dem Claude einen eigenen unsichtbaren Browser über die Headless2-Funktion im Hintergrund steuert, der auch viele Bot-Sperren umgeht, und Browser Harness von [Browser Use](https://browser-use.com/), das deinen eingeloggten Chrome direkt ansteuert, wenn es doch mal einen Login braucht. Die Skripte dafür schreibt Claude natürlich selbst.

Definiere zudem global eine feste Reihenfolge: zuerst eine vorhandene Schnittstelle oder ein CLI-Tool, dann der unsichtbare Browser und dann deine eingeloggte Browser-Session, ausschließlich nach deiner ausdrücklichen Freigabe, weil Claude dort in deinem Namen unterwegs ist und dich sonst beim Arbeiten hindert.

Wenn dich das interessiert, dann trag dich übrigens jetzt mal auf die Warteliste zu unserer [Browser Use Masterclass](https://browseruse.de) ein. Den Link dazu findest du in der Videobeschreibung.

### 13:53 – Tipp #12

**Leonard Schmedding**

Tipp Nummer zwölf: Nutze das Prinzip von [Ockhams Rasiermesser](https://de.wikipedia.org/wiki/Ockhams_Rasiermesser). Ockham's Razor ist die Regel, dass von allen Erklärungen die einfachste meist die richtige ist. Prof. Dr. [Marcus Hutter](https://de.wikipedia.org/wiki/Marcus_Hutter), mit dem ich hier regelmäßig spreche, hat 2000 das mathematische Modell der optimalen Superintelligenz erarbeitet ([AIXI](https://en.wikipedia.org/wiki/AIXI)), das genau auf diesem Prinzip aufbaut: Intelligenz ist gleich Kompression.

In der Praxis bekommst du jedoch oft das Gegenteil davon, sogenannten Token- und Context-Bloat, also aufgeblähte Dokumente, endlose Antworten und ständig redundante Texte. Ich setze das Prinzip selbst an zwei Stellen ein: im ersten Prompt, indem ich ausdrücklich nach der einfachsten Lösung frage, die das Ziel erreicht, und im Output-Loop, indem ich jedes Ergebnis noch einmal gegen genau diese Frage prüfen lasse.

Ein typisches Beispiel ist Webdesign. Denn Agents lieben es, dir überall Quellenangaben, Fußnoten und rechtliche Warnhinweise auf deine Website zu packen, die du gar nicht brauchst und die nichts mit dem eigentlichen Ziel zu tun haben, nämlich Besucher zu Kunden zu machen. Genau das verhinderst du mit diesem Prinzip.

### 14:56 – Tipp #13

**Leonard Schmedding**

Tipp Nummer 13: Nutze Claude Mods für wiederkehrende Nachrichten. Mods sind kleine Erweiterungen, mit denen du die Oberfläche von Claude Code selbst umbauen kannst, etwa mit eigenen Knöpfen über dem Eingabefeld. Und programmieren musst du dafür selbst nichts, du beschreibst Claude einfach, was du haben willst.

Ich habe zum Beispiel einen Mod als Prompt-Bibliothek, der meine Standardnachrichten auf Tasten legt. Kommt Claude mit einem Output oder einer Rückfrage, drücke ich zum Beispiel die Fünf und schicke damit genau diesen Satz hier ab: „Entscheide selbst nach dem übergeordneten Ziel und mach weiter. Nutze dabei das Ockham's-Razor-Prinzip."

Ein anderer nützlicher Mod ist Terminal Browser, mit dem du dir einen Browser direkt ins Terminal holst und die Website, an der Claude gerade baut, live neben dem Chat siehst, ohne ständig zwischen Terminal und Chrome hin und her springen zu müssen.

### 15:44 – Tipp #14

**Leonard Schmedding**

Nummer 14: Setze größere Ziele und starte größere Projekte. Laut [METR](https://metr.org/) löst Opus 5.5 Aufgaben, für die ein menschlicher Experte rund 39 Stunden braucht, mit einer Erfolgsquote von 50 %, und dieser Wert verdoppelt sich etwa alle dreieinhalb Monate. Doch die meisten geben Claude immer noch Aufgaben, die in fünf Minuten erledigt sind. Dabei hilft laut Anthropic schon der Satz, dass Claude ambitioniert sein soll.

Lydia Hallie schlägt dafür ein einfaches Experiment vor: Nimm eine Aufgabe, die deutlich größer ist als alles, was du Claude bisher gegeben hast. Starte sie in der Cloud, wo sie auch bei zugeklapptem Laptop weiterläuft, und schau, wo die Session hängen bleibt. Denn genau das ist der nächste Schritt, den du an Claude abgeben kannst. Anstatt zum Beispiel nur eine Website zu bauen, kannst du jetzt 1.000 Websites bauen.

### 16:30 – Tipp #15

**Leonard Schmedding**

Tipp Nummer 15: Lass Claude selbst mehrere Sessions managen. Vielleicht hast du schon mal gehört, dass Leute nur noch 10 bis 20 Sessions parallel managen und sonst nichts mehr in ihrem Arbeitsalltag machen, und dich gefragt, wie das eigentlich funktioniert.

Es gibt hier zwei Wege. Erstens Subagents: Claude schickt für eine Teilaufgabe einen Helfer mit eigenem, frischem Kontext los, der zum Beispiel eine Recherche erledigt und nur das Ergebnis zurückmeldet, sodass dein Hauptchat schlank bleibt. Oder, und das ist das Spannende, komplett eigenständige Sessions, die sich gegenseitig Nachrichten schicken. Du hast zum Beispiel in einem Fenster eine Session, die deine gesamte Website geplant hat, kennt und orchestriert, und dann zehn weitere parallele Sessions, die an einzelnen Sektionen, am Design, am Copywriting oder an der Security arbeiten.

Und um das alles noch besser zu organisieren, empfehle ich dir, Orca zu nutzen. Das ist ein Open-Source-Tool, mit dem du deutlich besser den Überblick behältst, wenn du dann nicht nur zehn, sondern 20, 30, 40 solcher parallelen Sessions am Laufen hast.

### 17:30 – Tipp #16

**Leonard Schmedding**

Tipp Nummer 16: Nutze Hooks als Sicherheitsnetz. Ein häufiges Problem im Design, zum Beispiel wenn du Folien baust: Du definierst perfekte Skills mit deinen Regeln, und trotzdem weichen die Modelle immer wieder davon ab, weil ein Skill eben nur Kontext ist und keine Garantie für ein perfektes Ergebnis.

Mir sind zum Beispiel folgende Dinge wichtig: Ich will niemals Treppen in Texten über zwei Zeilen, kein einzelnes Wort in einer Zeile und keine Gedankenstriche. Gerade bei großen Texten wie einer Präsentation oder Website passiert es aber ständig. Deshalb nutzt du dafür einen Hook, der nach jeder gespeicherten Folie oder Seite automatisch läuft, sie im Browser rendert, genau diese Fehler sucht und Claude Code sofort zurückschickt, wenn er einen findet.

Wichtig ist: Dein Skript muss mit dem [Exit Code](https://de.wikipedia.org/wiki/R%C3%BCckgabewert) 2 enden, denn nur dann bekommt Claude die Fehlermeldung zu sehen und muss nachbessern, während bei einem normalen Fehler mit Exit Code 1 die Aufgabe trotzdem als erledigt durchgeht. Ohne Hook kostet dich die Korrektur bei jedem Durchlauf vielleicht ein paar Sekunden. Aber mit Hook sparst du dir auf Dauer unglaublich viel Zeit und Nerven, weil du nicht einmal mehr diese kleinen Anmerkungen machen musst und erst die wirklich perfekten Endresultate präsentiert bekommst.

### 18:42 – Tipp #17

**Leonard Schmedding**

Nummer 17: Arbeite mit [Git](https://de.wikipedia.org/wiki/Git). Das ist besonders sinnvoll, wenn du zum Beispiel einen Marketing-Workspace mit mehreren Leuten nutzt oder einfach nur Skills mit anderen im Unternehmen teilst. Denn dann arbeitet jeder mit denselben Regeln, Skills, Hooks und Verbotsregeln, die einfach mit dem Repository mitkommen. Aber auch für dich allein lohnt es sich, schon allein zur Versionierung, weil jede Änderung, die Claude macht, nachvollziehbar ist und sich mit einem Klick wieder rückgängig machen lässt.

### 19:09 – So geht's weiter

**Leonard Schmedding**

Also, das waren 17 konkrete Tipps aus über 10.000 Stunden, mit denen du aus deinem Claude-Abo ein Vielfaches herausholst, vom Anfänger zum Profi wirst und gleichzeitig unabhängig von jedem einzelnen Anbieter bleibst.

Und wenn du jetzt vor allem bei Claude Kosten sparen willst, gibt es unseren [Claude-Kostenoptimierungs-Report](https://www.kiberatung.de/report/claude-kosten-report) als kostenfreies PDF. Den Link findest du unten in der Videobeschreibung, und das Video dazu habe ich dir jetzt hier noch einmal verlinkt. Schreib mir jetzt in die Kommentare, welcher Tipp neu für dich war und was du direkt umsetzen wirst. Wir sehen uns im nächsten Video wieder. Bis dahin, mach's gut, dein Leo.

---

Quelle: https://www.youtube.com/watch?v=AZ26UDqISdE
