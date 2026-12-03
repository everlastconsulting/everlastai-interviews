# Magnus Müller × Leonard Schmedding Interview

Magnus Müller · CEO & Co-Founder [Browser Use](https://browser-use.com/) · [@everlastai](https://www.youtube.com/@everlastai) · 2026-11-26 · 67 Min · Deutsch · [YouTube](https://www.youtube.com/watch?v=a-IkqL0b17w)

Magnus Müller ist CEO und Mitgründer von [Browser Use](https://browser-use.com/), einem der am schnellsten wachsenden [Open-Source](https://de.wikipedia.org/wiki/Open_Source)-Projekte der Welt, das [KI-Agenten](https://de.wikipedia.org/wiki/Intelligenter_Agent) Zugriff auf den Browser gibt. Im Gespräch in der [Bay Area](https://de.wikipedia.org/wiki/San_Francisco_Bay_Area) erklärt er, wie Agenten mit Tools wie [Browser Harness](https://github.com/browser-use/browser-harness) und Coding-Agenten wie [Claude Code](https://www.anthropic.com/claude-code) oder [Codex](https://openai.com/codex/) heute Webseiten bedienen, interne APIs per Reverse Engineering erschließen und so die letzte Meile der Automatisierung lösen. Es geht um den Unterschied zu klassischen Frameworks wie [Selenium](https://www.selenium.dev/) und [Playwright](https://playwright.dev/), um Benchmarks wie [OSWorld](https://os-world.github.io/), um Zusammenarbeit mit [Anthropic](https://www.anthropic.com/), [Google DeepMind](https://deepmind.google/) und [Manus](https://manus.im/), um Open-Weights-Modelle von [Qwen](https://qwenlm.github.io/), [DeepSeek](https://www.deepseek.com/) und [Xiaomi](https://www.mi.com/) sowie um die Frage, warum chinesische Labs beim [Reinforcement Learning](https://de.wikipedia.org/wiki/Best%C3%A4rkendes_Lernen) aufholen. Außerdem sprechen Magnus und Leonard über Agenten mit eigener Kreditkarte via [Stripe](https://stripe.com/), Krypto-Zahlungen über [x402](https://www.x402.org/), ein Internet ohne menschliche Nutzer, die [Intention Economy](https://en.wikipedia.org/wiki/Intention_economy), Saunaabende mit Forschenden aus den Frontier-Labs und warum das [Silicon Valley](https://de.wikipedia.org/wiki/Silicon_Valley) sich anfühlt wie eine Kirche voller Agent-Bauer.

## Timestamps

- [00:00](https://www.youtube.com/watch?v=a-IkqL0b17w&t=0s) – KI übernimmt den Computer
- [01:11](https://www.youtube.com/watch?v=a-IkqL0b17w&t=71s) – Interview Magnus Müller
- [01:41](https://www.youtube.com/watch?v=a-IkqL0b17w&t=101s) – GPT-6 Astra am Browser
- [03:26](https://www.youtube.com/watch?v=a-IkqL0b17w&t=206s) – Was ist Browser Use?
- [05:22](https://www.youtube.com/watch?v=a-IkqL0b17w&t=322s) – Benchmarks ausgereizt
- [08:20](https://www.youtube.com/watch?v=a-IkqL0b17w&t=500s) – Browser Harness im Alltag
- [09:06](https://www.youtube.com/watch?v=a-IkqL0b17w&t=546s) – Badewanne voller Geld
- [10:24](https://www.youtube.com/watch?v=a-IkqL0b17w&t=624s) – Selenium war gestern
- [13:23](https://www.youtube.com/watch?v=a-IkqL0b17w&t=803s) – APIs sind tot
- [17:20](https://www.youtube.com/watch?v=a-IkqL0b17w&t=1040s) – Manus & Co.
- [21:31](https://www.youtube.com/watch?v=a-IkqL0b17w&t=1291s) – Das Testing-Problem
- [24:18](https://www.youtube.com/watch?v=a-IkqL0b17w&t=1458s) – Was Frontier-Modellen fehlt
- [27:15](https://www.youtube.com/watch?v=a-IkqL0b17w&t=1635s) – 17.000 Tokens pro Sekunde
- [33:21](https://www.youtube.com/watch?v=a-IkqL0b17w&t=2001s) – Open Weights für Europa
- [36:05](https://www.youtube.com/watch?v=a-IkqL0b17w&t=2165s) – Holt China auf?
- [39:16](https://www.youtube.com/watch?v=a-IkqL0b17w&t=2356s) – Kein Browser mehr
- [41:31](https://www.youtube.com/watch?v=a-IkqL0b17w&t=2491s) – Agent mit Kreditkarte
- [42:47](https://www.youtube.com/watch?v=a-IkqL0b17w&t=2567s) – Krypto für Agenten?
- [45:27](https://www.youtube.com/watch?v=a-IkqL0b17w&t=2727s) – Tinder für Agenten
- [48:21](https://www.youtube.com/watch?v=a-IkqL0b17w&t=2901s) – Das geteilte Internet
- [52:07](https://www.youtube.com/watch?v=a-IkqL0b17w&t=3127s) – Fehlt uns die Kreativität?
- [53:41](https://www.youtube.com/watch?v=a-IkqL0b17w&t=3221s) – Sauna mit Anthropic
- [57:06](https://www.youtube.com/watch?v=a-IkqL0b17w&t=3426s) – Kirche voller Agent-Bauer
- [59:29](https://www.youtube.com/watch?v=a-IkqL0b17w&t=3569s) – KI, die dich kennt
- [1:05:59](https://www.youtube.com/watch?v=a-IkqL0b17w&t=3959s) – Start mit Browser Harness

## Transcript

### 00:00 – KI übernimmt den Computer

**Magnus Müller**

Wenn wir Menschen nicht mehr im Internet sind, wie sieht das Internet dann aus?

**Leonard Schmedding**

Egal, welche Aufgabe du hast, privat oder im Unternehmen: Was du am Computer machst, kann KI heute schon besser.

**Magnus Müller**

Die Leute verwenden nicht mehr Chrome. Rein theoretisch hast du jetzt jemanden, der alles für dich machen kann, einfach für dich da ist und alles über dich kennt, also dein ganzes Leben. Und wenn wir das umdrehen, dass die KI uns promptet, anstatt dass wir die KI prompten, und wir sagen einfach nur, was unsere Wünsche sind, und basierend darauf macht sie uns Vorschläge. Was sich jetzt ändert, ist, dass die KI das direkt für dich machen kann. Ich kann meinem Computer wirklich alles sagen und er macht das für mich. Und dann ist die Frage: Okay, was machen wir dann? Als Menschen sollten wir viel eher dazu da sein, einfach die Ideen zu haben. Diese Aufgaben erfordern nicht viel Intelligenz, die ziehen einfach nur die Energie aus uns heraus.

**Leonard Schmedding**

Dass wir teilweise noch dabei zugucken können, wie dann geklickt wird.

**Magnus Müller**

Und du denkst: Jetzt klick doch, jetzt klick doch, jetzt klick doch, und es klickt nicht. Und jetzt merkst du, wie es einfach fliegt, und das ist so magisch. Ich glaube, in 50 Jahren wird man zurückschauen und fragen: Wie, du hast das noch selbst gemacht?

**Leonard Schmedding**

Wäre es nicht langfristig besser, das Internet komplett zweizuteilen? Browser Use würde in dieser Welt ja eigentlich komplett wegfallen, oder?

### 01:11 – Interview Magnus Müller

**Leonard Schmedding**

Ich freue mich, heute mit Magnus Müller zu sprechen. Magnus ist CEO und Mitgründer von [Browser Use](https://browser-use.com/), einem der am schnellsten wachsenden Open-Source-Projekte der Welt, das KI-Agenten Zugriff auf den Browser gibt. Genau darüber wollen wir heute sprechen: Wie gut sind KI-Agenten am Computer wirklich schon, was sind die wichtigsten Trends und Use Cases, die man jetzt kennen muss, und wie können wir uns auf diese neue Welt der Agent Economy richtig vorbereiten?

### 01:41 – GPT-6 Astra am Browser

**Leonard Schmedding**

Magnus, [OpenAI](https://openai.com/) hat zum Launch von GPT-6 Astra großgeschrieben: Alles, was du am Computer tun kannst, kann KI jetzt auch für dich tun. Das soll also das erste Modell sein, das so richtig stark im [Computer Use](https://en.wikipedia.org/wiki/Computer-using_agent) ist. Erstmal eine Einordnung von deiner Seite: Wie gut sind diese KI-Modelle jetzt wirklich schon am Browser und am Computer?

**Magnus Müller**

Ich würde sagen, die Verlässlichkeit und das Vertrauen sind dieses Jahr extrem in die Höhe geschossen. Letztes Jahr haben wir noch sehr gestruggelt, da mussten die Leute riesengroße Prompts schreiben, um dem Modell ganz genau zu sagen, wie es sich Schritt für Schritt verhalten soll. Das hat sich dieses Jahr komplett verändert. Dieses Jahr packen die Leute ihre Kreditkarte und all ihre Daten in das Modell und vertrauen komplett darauf, dass es die Aufgabe im Browser verlässlich erledigen kann. Das haben wir schon seit [Claude Opus](https://www.anthropic.com/claude) 4.5 und Opus 4.6 gesehen. Anfang des Jahres ging es los, dass diese Verlässlichkeit da war, und jetzt ist Schritt für Schritt das Vertrauen komplett da. Du denkst dir, das Modell ist besser als du selbst, und du vertraust ihm all deine Sachen an.

**Leonard Schmedding**

Was ich wirklich wichtig finde, Magnus: Du lebst ja hier in der Bay Area, morgen findet hier der Developer Day von OpenAI statt. Für dich sind all diese Dinge schon normal, aber es gibt super viele Menschen da draußen, die vielleicht noch nie von Browser Use gehört haben und gar nicht wissen, was schon alles möglich ist. Gerade im Hinblick auf [Meta](https://about.meta.com/) mit Muse und OpenAI, die wahrscheinlich auch einen Konkurrenten veröffentlichen, Grok Board: Wir sehen jetzt erstmals, dass immer mehr Privatanwender verstehen, welchen Mehrwert KI-Agenten liefern.

### 03:26 – Was ist Browser Use?

**Leonard Schmedding**

Hast du vielleicht mal ein paar ganz konkrete Beispiele? Was ist Browser Use überhaupt, wie setzen Menschen es heute ein, und wieso ist das so wichtig für KI-Agenten?

**Magnus Müller**

Die meisten Leute kennen wahrscheinlich [ChatGPT](https://chatgpt.com/). Da promptet man etwas, bekommt eine Antwort und macht dann irgendetwas mit der Antwort. Vielleicht kopiert man sie woanders hin oder nimmt einen Teil heraus. Oder das Modell gibt dir eine Anleitung, wie du in den Einstellungen von [Slack](https://slack.com/) etwas verändern kannst, Schritt für Schritt, du liest das in ChatGPT und gehst dann rüber, um zum Beispiel einen Slackbot zu erstellen. Was sich jetzt ändert, ist, dass die KI das direkt für dich machen kann. Anstatt dass du es ausführst und die KI dir nur sagt, was du tun sollst, kann die KI es jetzt selbst machen. Damit kannst du den Long Tail von dem automatisieren, was du am Computer machst.

Du musst einfach nur überlegen: Was machst du selbst den ganzen Tag im Browser? Vielleicht kaufst du neue Flugtickets. Du fliegst irgendwohin und musst danach einen Zug buchen. Um den Zug zu buchen, musst du dich erst in die Zugplattform einloggen oder einen Account erstellen. Das sind alles diese Edge Cases. Dann funktioniert dein [PayPal](https://www.paypal.com/)-Account gerade nicht, also gehst du erst in PayPal und aktualisierst etwas, und dann buchst du. Danach schreibst du eine Nachricht in [WhatsApp](https://www.whatsapp.com/), dass es geklappt hat. Das sind ganz häufig viele kleine Schritte, die sich aneinanderreihen und mit denen wir Tag für Tag am Computer arbeiten. Und das ist jetzt die Magie von Browser Use, dass KI das zum ersten Mal richtig für uns machen kann und damit den Long Tail, diese letzte Meile der Automatisierung, für uns übernimmt.

### 05:22 – Benchmarks ausgereizt

**Leonard Schmedding**

Wir werden gleich noch darauf zurückkommen, welche konkreten Use Cases es für Unternehmen gibt, da habe ich einige spannende Punkte. Lass uns das zunächst in Benchmarks und Zahlen fassen. Ein Benchmark, den ich mir immer gerne anschaue, wenn ein neues Modell rauskommt, ist [OSWorld](https://os-world.github.io/) bzw. OSWorld 2.0. GPT-6 Astra lag jetzt bei 72,6 Prozent bei Aufgaben, für die Menschen anderthalb Stunden am Rechner brauchen, und das doppelt so schnell wie das Vorgängermodell. Ist dieser Benchmark aus deiner Sicht überhaupt gut, und wie messt ihr, wie gut diese Browser-Agents tatsächlich schon am Rechner sind?

**Magnus Müller**

Wir nutzen diese Benchmarks intern nicht so viel. Der Hauptgrund ist, dass wir meistens eher Use Cases nehmen, die wir in der echten Welt bei unseren Usern sehen, und diese in Benchmarks packen. Benchmarks wie OSWorld werden meistens von Wissenschaftlern kreiert, die sich überlegen, was interessante Use Cases sein könnten. Wir nehmen sie immer von echten Usern. Der zweite Grund: Ich finde, diese Benchmarks sind sehr ausgereizt, die Modelle erreichen dort sehr hohe Accuracy. Deshalb ist eine unserer Kernaufgaben, die wir aktuell den ganzen Tag machen, härtere Benchmarks zu erstellen. Wir nehmen also viel schwierigere Aufgaben, bei denen die Modelle vielleicht nur 50 Prozent Accuracy haben oder sogar noch viel weniger.

Das ist eine unserer Hauptstärken in der Zusammenarbeit mit den Labs, also hier mit [Anthropic](https://www.anthropic.com/), [SpaceX](https://www.spacex.com/) und [DeepMind](https://deepmind.google/), weil die sich alle sehr für diese Benchmarks interessieren. Wir erstellen intern Benchmarks, und wenn wir auf [X](https://x.com/) zeigen, dass ihre Modelle jetzt besser sind, reposten sie das alle. Und wenn wir sagen, dass ihre Modelle schlechter sind, stehen sie direkt auf der Matte, wollen mit uns sprechen und fragen: Hey, warum sagt ihr das? Das ist also ein sehr guter Weg, die Aufmerksamkeit der AI-Researcher zu bekommen, indem man sehr gute Benchmarks für sie erstellt.

**Leonard Schmedding**

Was aus meiner Sicht wirklich wichtig festzuhalten ist, und da interessiert mich auch deine Meinung: Die KI-Modelle liegen jetzt bei einem [IQ](https://de.wikipedia.org/wiki/Intelligenzquotient) von 150 und mehr, der Mensa-Norway-Test ist im Prinzip gelöst. Wir können also davon ausgehen, dass KI in den meisten Aufgaben schon intelligenter ist als wir. Und jetzt haben wir Aussagen von den Tier-1-Labs und unter anderem auch von dir, dass die Modelle auch am Rechner besser sind. Können wir also im Kern festhalten: Egal, welche Aufgabe du hast, privat oder im Unternehmen, was du am Computer machst, kann KI heute schon besser? Würdest du das unterschreiben?

**Magnus Müller**

Ja, das würde ich unterschreiben. Ich nutze Browser Use zum Beispiel sehr viel für Sachen, die ich noch nicht kenne. Sagen wir, ich muss einen Teammate im Cloud-Portal von [Azure](https://azure.microsoft.com/) hinzufügen. Ich habe das noch nie gemacht und habe keine Ahnung, wo das geht. Natürlich kann ich herausfinden, wie das funktioniert, und es dann zuverlässig erledigen, aber das ist keine Aufgabe, die viel Intelligenz braucht. Das ist eher ein Interaktionsproblem als ein Intelligenzproblem. Dadurch, dass wir Browser Use den KI-Modellen zur Verfügung stellen, können diese super intelligenten Modelle mit dem Computer interagieren, und dadurch ist das kein Problem mehr.

### 08:20 – Browser Harness im Alltag

**Leonard Schmedding**

Wie setzt du denn selbst Browser Use ein? Ihr habt ja eine ganze Vielzahl an Produkten. [Browser Harness](https://github.com/browser-use/browser-harness) nutze ich zum Beispiel relativ intensiv und habe einige Use Cases bei uns im Unternehmen und für Kunden damit umgesetzt. Was ist für dich das Go-to-Produkt, das du wirklich täglich in deinen eigenen Workflows einsetzt?

**Magnus Müller**

Das ist hauptsächlich auch Browser Harness. Das funktioniert so: Du hast einen normalen Agenten wie [Claude Code](https://www.anthropic.com/claude-code) oder [Codex](https://openai.com/codex/), mit dem wir den ganzen Tag arbeiten, und als Tool geben wir ihm Browser Harness. Das ermöglicht ihm, verlässlich mit dem Browser zu interagieren. Das ist das Haupt-Setup, das sehr gute Retention hat, das alle Teammates verwenden und das ich selbst den ganzen Tag nutze, um alles auf meinem eigenen Rechner für mich persönlich zu automatisieren.

### 09:06 – Badewanne voller Geld

**Leonard Schmedding**

Gab es Use Cases, an die du vorher selbst nicht gedacht hast oder bei denen du überrascht warst, dass KI das schon kann?

**Magnus Müller**

Bei allen Use Cases, die ich bei uns sehe, geht es darum, die letzte Meile zu automatisieren, und auf die meisten wäre ich selbst nie gekommen. Zum Beispiel im B2B-Bereich: Eine Bank oder sagen wir [Stripe](https://stripe.com/) oder ein anderer Payment-Provider bekommt einen neuen User und muss jetzt überprüfen, ob das Fake ist oder eine echte Firma. Das generell zu lösen ist sehr schwer. Es gibt keine API, die dir sagen kann, ob dieser Mensch oder diese Firma echt ist. Was sie dann machen: Sie nehmen Browser Use, gehen auf die Website und scrollen durch. Sie klicken auf die Links, schauen, ob es überhaupt Links gibt, klicken auf die Social-Media-Links, und dann landest du auf der [Instagram](https://www.instagram.com/)-Seite, und da liegt jemand in einer Badewanne voller Geld. Dann ist schon klar: Okay, das flaggen wir lieber. Für so etwas kannst du kein Automatisierungsskript schreiben, das für alle Webseiten funktioniert. Du brauchst Intelligenz im Loop der Automatisierung.

### 10:24 – Selenium war gestern

**Leonard Schmedding**

Das sollten wir vielleicht noch mal erklären, denn die Idee, den Browser per Automation zu steuern, ist ja gar nicht so neu. [Selenium](https://www.selenium.dev/) und [Playwright](https://playwright.dev/) sind schon ziemlich alt, Selenium sogar rund 20 Jahre. Wie unterscheidet sich Browser Use von diesen alten Frameworks wie Playwright, Selenium und [SeleniumBase](https://seleniumbase.io/)?

**Magnus Müller**

Die zwei Hauptprobleme dieser Frameworks: Erstens musst du ein Skript schreiben, und zweitens musst du das Skript fixen, wenn sich die Website ändert. Wenn du jetzt Intelligenz in die Gleichung einbeziehst, musst du es erstmal nicht schreiben, weil die Intelligenz selbst herausfinden kann, wie sie mit jeder neuen Seite interagiert. Und wenn sich die Seite verändert, kann die Intelligenz die Automatisierung einfach anpassen, und es funktioniert weiter. Das Versprechen ist also eine viel höhere Reliability.

**Leonard Schmedding**

Und was macht ihr dann anders? Grundsätzlich könnte ich ja auch sagen, dieses Selenium- oder Playwright-Skript könnte auch ein Coding-Agent schreiben. Wieso brauche ich noch Browser Use?

**Magnus Müller**

Das Hauptmerkmal von Browser Use ist, wie einfach wir es für jeden Endnutzer machen, mit dem Browser zu interagieren. Du kannst jegliche Tools verwenden. Wir benutzen auch Playwright, unsere Modelle verwenden Playwright, um mit dem Browser zu interagieren. Eines unserer Hauptdinge ist, wie einfach das ist: Die Leute sagen ihrem Agenten einfach, nutze Browser Use, und es funktioniert. Und dann haben wir ganz viele Microservices, die wir rund um das AI-Browser-Ökosystem gebaut haben.

Eines der wichtigsten ist der Stealth-Browser in der Cloud. Wenn ich etwas für mein Business automatisieren möchte, kann das nicht mehr auf meinem eigenen MacBook laufen, sondern muss in der Cloud laufen. Und dann hast du ganz viele Probleme: Ein Browser in der Cloud läuft auf [Linux](https://de.wikipedia.org/wiki/Linux), und über 50 Prozent der Websites würden dich direkt blocken. Selbst bei einer [Google](https://www.google.com/)-Suche wirst du direkt geblockt, weil du als Bot erkannt wirst. Das ist eine unserer Hauptstärken: Wir können diese Cloud-Browser so aussehen lassen, als wäre es dein lokaler Browser, und dann hast du eine sehr ähnliche Erfahrung, als würdest du direkt deinen lokalen Browser verwenden.

**Leonard Schmedding**

Ich habe einen sehr ähnlichen Use Case für WhatsApp, weil WhatsApp keine öffentlichen APIs anbietet, nicht einmal über das Business-Portal. Ich habe dort eine Claude-Code-Session im Browser sitzen, die permanent in WhatsApp eingeloggt ist. Das funktioniert auch bei anderen Social-Media-Kanälen, die relativ streng sperren. [Medium](https://medium.com/) wäre so ein Beispiel. Medium ist extrem restriktiv, da kriegst du immer die [Cloudflare](https://www.cloudflare.com/)-Prüfung rein, und mit Browser-Use-Tools habe ich es geschafft, das konstant zu umgehen und Social-Media-Automations darüber umzusetzen.

**Magnus Müller**

Das ist eine neue Art der Interaktion, bei der wir das, was wir lokal machen wollen, einfach in der Cloud haben möchten, und das muss gelöst werden.

### 13:23 – APIs sind tot

**Leonard Schmedding**

Was mich noch interessieren würde: Wie siehst du die B2B-Use-Cases? Eines der größten Themen im deutschsprachigen [Mittelstand](https://de.wikipedia.org/wiki/Mittelstand) ist, dass man uralte [ERP](https://de.wikipedia.org/wiki/Enterprise-Resource-Planning)-Systeme, Praxismanagementsysteme, Praxissoftware und [CRM](https://de.wikipedia.org/wiki/Customer-Relationship-Management)-Systeme hat, die keine öffentlichen APIs zur Verfügung stellen. Das ist wirklich einer der größten Flaschenhälse der Automatisierung im Mittelstand: Es gibt uralte Softwarehäuser, die einfach sagen, nein, wir geben euch keine öffentliche API, oder es dauert ein Jahr. Wir hatten schon einige Fälle, in denen es ein Jahr gedauert hat und die dann noch 3.000 bis 4.000 Euro haben wollten, nur um eine API bereitzustellen, was eigentlich Irrsinn ist.

Welche Use Cases siehst du hier, und ist das nicht eigentlich aus der Zeit gefallen? Ich habe mal den Claim abgesetzt: Öffentliche APIs sind tot. Wenn ihr mit solchen Unternehmen zu tun habt, lasst es einfach bleiben und nutzt Browser Use, Computer Use oder andere Wege, über die wir gleich noch sprechen, denn ihr braucht diese öffentlichen APIs im Kern nicht mehr. Ich glaube, ganz viele da draußen haben noch nicht realisiert, dass man heute de facto alles automatisieren kann. Man ist nicht mehr durch öffentliche APIs gebottlenecked.

**Magnus Müller**

Das ist ein magischer Moment, den sehr viele Nutzer haben: dass du dir diese APIs selbst erstellen kannst. Auch wenn das Tool keine APIs anbietet, gibt es bei einem Webportal ja eigentlich schon APIs, um die Daten auf der Webseite darzustellen. Mit Browser Harness zum Beispiel kannst du diese privaten APIs direkt sehen und dir selbst ein Tool bauen, das sie direkt anspricht. Das funktioniert sehr gut, um Daten von einer Webseite zu extrahieren, etwa für einen Export. Du hast ein CRM mit 10.000 Kontakten und würdest sie gerne herunterladen, aber das Portal bietet keinen Button, um alle 10.000 zu exportieren.

Früher hätte man vielleicht jemanden angestellt, um ein Skript zu schreiben, oder, noch wahrscheinlicher, man wäre durchgegangen, hätte alles kopiert und woanders eingefügt, 10.000 Mal hin und her. Das ist es, was so viele Menschen den ganzen Tag machen. Jetzt kannst du einfach reingehen, und der Agent sieht genau, was im Browser unterhalb dessen passiert, was wir Menschen sehen. Er erkennt: Da gibt es diese API-Schnittstelle, die diese 10.000 Datensätze im Portal darstellt. Dann kann er direkt diesen Endpunkt ansprechen, die Daten herunterladen und zum Beispiel in eine Excel-Datei packen.

**Leonard Schmedding**

Das ist super wichtig, und ich will das gerne noch mal unterstreichen, weil wir da einige Use Cases und Kundenprojekte haben. Ein Beispiel aus dem Schulungsbereich: Super viele Leute haben Schulungs- und Mitgliederportale, in denen sie Schulungsvideos für Kunden oder Mitarbeiter bereitstellen. Das Problem ist, dass diese Portale keine vernünftigen KI-Chatbots anbieten oder die ein paar tausend Euro im Jahr kosten. Im Kern geht es ja nur darum, mit all deinen Transkripten und Videos chatten zu können.

**Magnus Müller**

Ja, ja.

**Leonard Schmedding**

Und die bieten keine öffentliche API, um die Videos abzusaugen und die Transkripte zu ziehen. Genau dafür nutzen wir, nur als Beispiel, Browser Harness, um die [DOM](https://de.wikipedia.org/wiki/Document_Object_Model)-Struktur zu analysieren, lassen Claude Code die internen APIs komplett reverse engineeren, im Zweifel noch einen Skill daraus bauen, und dann können wir hunderte Videos im Batch herunterziehen, transkribieren und daraus einen Chatbot bauen. Oder umgekehrt: Wenn ich Kurse erstelle, hunderte Videos im Batch ins Schulungsportal hochladen, weil es dafür einfach keine API gibt. Und man muss sich wirklich mal vor Augen führen, was das bedeutet.

**Magnus Müller**

Für Menschen, die bisher einfach die ganze Woche nur Daten hin und her kopiert haben, zum ersten Mal diese Magie zu sehen: Diese Aufgabe erfordert nicht viel Intelligenz, sie zieht einfach nur die Energie aus uns heraus. Und dann zu sehen, wie zum ersten Mal eine KI ihnen dabei helfen kann und sie einfach nur zuschauen, wie sie das macht, das ist für viele Menschen echt sehr magisch.

### 17:20 – Manus & Co.

**Leonard Schmedding**

Wo sitzt ihr eigentlich überall drin? Du hast mir erzählt, ihr seid jetzt auch schon im Gespräch mit Muse, Grok Board und so weiter. Ich weiß, ihr habt mit [Manus](https://manus.im/) zusammengearbeitet. Wo seid ihr überall integriert?

**Magnus Müller**

Du kannst dir das so vorstellen: Jeder, der einen generellen KI-Agenten hat, wie zum Beispiel Manus oder jetzt Grok Board, Muse, Instinct, alle General Agents, braucht irgendein Tooling, um mit dem Browser zu interagieren. Für Manus zum Beispiel sind wir das Tooling, das zuverlässig mit dem Browser interagieren kann. Unsere Hauptprodukte sind alle [Open Source](https://github.com/browser-use/browser-use), die kann also jeder kostenlos auch on-prem für sich selbst nutzen. Wir haben ein paar Bezahlprodukte, zum Beispiel den Cloud-Browser, wenn du Infrastruktur in der Cloud brauchst.

Unsere Hauptkunden sind AI-Startups und AI-Automation-Teams, die etwas automatisieren, zum Beispiel für Enterprise-Kunden oder für andere, die selbst nicht so viele Berührungspunkte mit KI haben. Und bei den AI-Startups gibt es auch ein Segment mit den Foundation Labs, also [DeepMind](https://deepmind.google/) und einfach allen großen Labs, die unsere Library auch sehr nutzen, zum Beispiel für [QA-Testing](https://de.wikipedia.org/wiki/Softwaretest)-Use-Cases, um Software auf Bugs zu prüfen. Unser Kernsegment sind also AI-Startups, AI-Automation-Teams und die Foundation Labs.

**Leonard Schmedding**

Was vielleicht auch noch wichtig ist festzuhalten: wann man was einsetzt. Wir haben jetzt über Browser Use, Computer Use und das Reverse Engineering interner APIs gesprochen. Ich kann für mich sprechen: Wir nutzen das Reverse Engineering interner APIs für wiederkehrende Workflows. Ein anderes Beispiel: Wenn ich in die USA fliege, brauche ich das [ESTA](https://esta.cbp.dhs.gov/)-Formular auf der Behördenwebsite. Oder Hotelbuchung, Flugbuchung, einmalige Dinge: Da lasse ich einfach Browser Harness im Hintergrund in der Claude-Code-Session durchlaufen, lasse es das einmal machen, und dann ist es erledigt. Würdest du das auch so sehen, oder wie nutzt du es?

**Magnus Müller**

Sehr ähnlich, das sind eigentlich die zwei Hauptpunkte. Einmal sehr wiederkehrende Aufgaben, die du immer wieder laufen lassen möchtest, bei denen es irgendwann Sinn macht, dir eine eigene API zu bauen oder dem Agenten zu sagen, er soll sie für dich bauen. Dann kannst du es einfach on schedule laufen lassen: Jeden Morgen eine Nachricht raussenden, jeden Morgen alle meine Docs auf Probleme prüfen, einmal die Woche meine Wettbewerber scannen und schauen, ob die etwas Neues haben, das wir kopieren sollten, oder alle Probleme scannen, die diese Woche auf X und allen Social-Media-Plattformen über meine Firma gepostet wurden, und mir Screenshots von jedem einzelnen Problem machen. Solche wiederkehrenden Aufgaben lassen sich sehr gut automatisieren.

Das Zweite sind einzelne Aufgaben, wie einen Flug zu buchen, ein sehr langes Formular auszufüllen oder einen Slackbot aufzusetzen. Es ist so nervig, in die Slack-UI zu gehen, die richtigen IDs hin und her zu kopieren, dein Coding-Agent schreibt dir etwas, du brauchst den richtigen API-Key und weißt gar nicht, wo. Und du denkst dir: Das verbraucht doch nicht viel Intelligenz. Du musst nur verstehen, wie die UI funktioniert und wie du das ins richtige Feld kopierst. Das ist eigentlich so nervig und nicht das, was du machen möchtest. Als Menschen sollten wir viel eher dazu da sein, die Ideen zu haben und zu sagen: Okay, ich möchte jetzt einen Slackbot, und dann soll der einfach existieren.

**Leonard Schmedding**

Wenn du diese Videos hier schaust und regelmäßig Neues dabei lernst, dann ist es wichtig, das auch mal in die Umsetzung zu bringen und eine eigene App zu entwickeln. Die meisten unterschätzen, wie einfach es geworden ist, Apps mit KI zu bauen. Du musst kein Tech-Milliardär in San Francisco sein, du musst nicht studieren und auch nicht programmieren können. Jeder kann heutzutage eine App bauen. Schau mal: 19 Prozent aller [YC](https://www.ycombinator.com/)-Gründer hier in der Bay Area sind mittlerweile Solo-Gründer, also Einzelpersonen, die eine ganze App aus dem Boden stampfen und in die Lüfte katapultieren. Genau das zeige ich dir in unserer Agentic Coding Masterclass. Geh einfach auf [vibecoding.de](https://vibecoding.de) und lerne, wie du deine eigene App bauen und deine Idee endlich auf die Straße bringen kannst. Und damit zurück ins Video.

### 21:31 – Das Testing-Problem

**Leonard Schmedding**

Wie konkret hilft Browser Use beim Erstellen von Apps? Das ist ja auch ein Riesenthema, Agentic Coding, Apps bauen. Wie nutzt ihr Browser Use in diesem Kontext?

**Magnus Müller**

Das war dieses Jahr ein krasser Gamechanger für uns. Nachdem die Coding-Agents so gut wurden, war der Haupt-Bottleneck immer das Testing. Darin hast du eigentlich den Großteil deiner Zeit verbracht. Der Coding-Agent macht etwas, und du prüfst, ob es funktioniert. Du gehst in die UI, klickst den Button, funktioniert das? Du testest andere Features, funktionieren die noch? Du gehst in eine UI, kopierst einen API-Key, um etwas aufzusetzen. Du gehst zu [Hetzner](https://www.hetzner.com/), um dir eine neue Maschine aufzusetzen. All diese Workflows finden im Browser statt, und sie erfordern nicht viel Intelligenz. Man muss eher lernen, wie sie funktionieren oder wie man etwas richtig hinüberkopiert.

Seitdem Browser Use dieses Jahr so magisch funktioniert und die Modelle richtig verstehen, wie man es mit unserem Tool macht, ist auch dieser Teil gelöst. Dadurch wird der komplette Loop gelöst. Ich kann sagen: Ich habe eine Idee, ich möchte ein neues Feature, ich möchte diese Woche ein EU-Deployment haben. Dann kann der Coding-Agent das machen, und Browser Use kann es im Browser testen, ein Video erstellen und mir am Ende zeigen, wie getestet wurde. Dann sagt es vielleicht: Oh, in der [AWS](https://aws.amazon.com/)-Konsole müssen wir neue Parameter setzen. Okay, kann ich auch für dich machen. Und am Ende bin ich eigentlich nur noch dazu da, meine Idee ins Tool zu geben. Am Ende sehe ich ein Video und habe das Gefühl: Okay, das macht Sinn, das Modell ist schlauer als ich, ich vertraue ihm, der Output sieht gut aus. Ich frage noch, ob es dieses und jenes berücksichtigt hat, es sagt ja, zeigt mir, dass es funktioniert, und dann vertraue ich ihm.

**Leonard Schmedding**

Auch Frontend-Design ist sicherlich ein Riesenthema, auch für ganz normale Angestellte, zum Beispiel wenn du Präsentationen mit HTML erstellst. Egal wie gut du deinen Skill baust, es gibt immer noch Designfehler und Dinge, die wiederkehrend falsch gemacht werden. Dann kann man zum Beispiel einen Hook einrichten, der eine Playwright-Session startet, Screenshots macht und prüft, ob das Design der Norm entspricht, und dann wird so lange im Loop korrigiert, bis der Output des Frontend-Designs oder der Präsentationen ideal ist. Da sehe ich, dass Leute unfassbar viel Zeit verschwenden, immer wieder hin und her zu chatten, das passt nicht, das passt nicht, obwohl man schon zehnmal korrigiert hat.

**Magnus Müller**

Das habe ich auch gemacht. Das ist einer der größten Use Cases von Browser Use, das QA-Testing von Webseiten, bei dem gerade für Softwareentwickler jetzt der komplette Loop automatisiert werden kann.

### 24:18 – Was Frontier-Modellen fehlt

**Leonard Schmedding**

Wie wichtig sind eigentlich noch die Frontier-Modelle? Wir haben gerade über Benchmarks gesprochen, das ist ja ein Riesenthema für diese Unternehmen, immer besser in OSWorld-Benchmarks und Computer Use zu werden. OpenAI hat ja dieses Mercury-Projekt gestartet, bei dem explizit Excel-Aufgaben von Finanzmanagern von [Goldman Sachs](https://www.goldmansachs.com/) und anderen abgefilmt werden, weil man explizit besser im Computer Use und Browser Use werden will. In welchen konkreten technischen Dingen können die Modelle aus deiner Sicht überhaupt noch besser werden, wenn sie Frameworks wie eures haben? Geschwindigkeit wäre vielleicht ein Punkt, aber was siehst du da noch?

**Magnus Müller**

Wenn du einen Task hast, den du nur einmal machen möchtest, wie einen Flug buchen, dann haben die Leute schon immer einfach das beste Modell verwendet, um maximales Vertrauen zu haben. Sobald du einen Task hast, den du immer wieder laufen lassen möchtest, zum Beispiel zu erkennen, ob eine Webseite Fraud ist oder eine echte Firma, haben die Leute mehr Zeit in lange Prompts investiert und dafür ein billigeres Modell verwendet. Lange war das zum Beispiel [Gemini](https://deepmind.google/technologies/gemini/) 3 Flash. Aktuell sehen wir in unserer Cloud, dass das meistverwendete Modell Luna in xhigh ist, also mit hohem Reasoning-Level von OpenAI. Das ist das kleinere Modell von OpenAI, einfach weil es so viel billiger ist als das größere und gleichzeitig sehr verlässlich. At scale kannst du mit dem Modell, das gut genug ist, sehr viel Geld sparen. Das ist der aktuelle Stand: Luna wird meistens verwendet, und Astra für einzelne, sehr komplexe Aufgaben, die du vorher noch nicht kennst.

Der Hauptpunkt, an dem Frontier-Modelle wie Astra noch besser werden können: Wenn wir Evals für OpenAI machen, lassen wir meistens einen Task achtmal laufen, genau den gleichen Task. Am Ende sehen wir: Einmal hat es die Aufgabe nicht geschafft, dreimal hat es sie geschafft, und die restlichen Male hatte es mittlere Probleme. Aber es gibt gigantische Unterschiede darin, wie viel Zeit es gebraucht hat. Auch in den drei Fällen, in denen es geklappt hat, hat es einmal 5 Minuten und einmal eine Stunde gebraucht. OpenAI möchte natürlich, dass es immer extrem effizient ist. Daran arbeiten sie aktuell sehr viel im Post-Training, damit das Modell die richtigen Strategien lernt, um solche Aufgaben extrem schnell zu lösen. Manchmal sind das Kleinigkeiten: Du hast 100 Links und musst für alle 100 etwas machen. Es gibt einen riesigen Unterschied, ob du zuerst die 100 Links holst und das dann parallelisierst, oder ob das Modell entscheidet: Ich fange einfach mal mit dem ersten an, dann das zweite, dann das dritte, und dann dauert es eine Stunde. Da kann man bei den Frontier-Modellen aktuell noch sehr viel herausholen.

### 27:15 – 17.000 Tokens pro Sekunde

**Leonard Schmedding**

Also im Wesentlichen Kosten und Geschwindigkeit. Das ist ein super interessanter Punkt. Es gibt diese Website [ChatJimmy](https://chatjimmy.ai/), keine Ahnung, ob du die kennst, von dem kanadischen Chiphersteller [Taalas](https://taalas.com/), der jetzt auch von [AMD](https://www.amd.com/) gekauft wurde. Da kannst du eine Frage stellen, und das sind 17.000 Tokens pro Sekunde. Du sagst, schreib mir einen Artikel mit 3.000 Wörtern, und der ist sofort da. Das ist für mich ein starkes Beispiel dafür, wie schnell KI werden kann. Eine Welt, die ich mir vorstellen kann: Browser Use und Computer Use werden so schnell, dass man gar nicht mehr folgen kann. Es ist ja eigentlich schon absurd, dass wir teilweise noch dabei zugucken können, wie geklickt wird und all diese Sachen gemacht werden.

**Magnus Müller**

Klick doch.

**Leonard Schmedding**

Ja, genau, und dann geht es doch relativ langsam. Welche Entwicklung siehst du in diesem Bereich?

**Magnus Müller**

Gerade letzte Woche ist in dem Bereich extrem viel passiert. Vor einer Woche kam dieses Modell Chef heraus, keine Ahnung, ob du das gesehen hast. Das ist eine neue Architektur, die anders ist als [LLMs](https://de.wikipedia.org/wiki/Large_Language_Model) und sehr schnell darin, Entscheidungen zu treffen. Einer der interessantesten Use Cases für das Modell ist Browser Use, weil du für Browser Use nicht so viel Text generieren musst. Es geht eher darum, Entscheidungen zu treffen: welches Tool du verwenden möchtest, ob du klicken, schreiben oder scrollen möchtest. Und darin ist es sehr schnell und gut.

Wir haben ein kleines neues Repository gebaut, das heißt Chef Ultra Fast, und mit einem einzigen Post hat es in einer Woche 20.000 Stars auf [GitHub](https://github.com/) bekommen, obwohl wir nur drei Commits in diesem Repository gemacht haben. Also extrem wenig, und die Leute lieben das. Die Leute sind aktuell so fasziniert davon, wie schnell KI werden kann. Seitdem das letzte Woche so explodiert ist, haben wir dieses Wochenende sehr viel Zeit investiert, um sehr schnelle Versionen von Browser Use zu bauen, und wir haben neue Harnesses entwickelt, die schon drei- bis viermal schneller sind. Das ist so magisch: Wenn du vorher gesagt hast, buch mir einen Flug, hast du immer auf [Google Flights](https://www.google.com/travel/flights) zugeschaut und gewartet, wann es den nächsten Klick macht. Dann klickt es, und dann denkst du: Jetzt klick doch, jetzt klick doch, jetzt klick doch, und es klickt nicht. Und jetzt merkst du, wie es einfach fliegt und schneller durch die UI geht, als du es selbst tun würdest, und du denkst dir: Wow, ich freue mich so darauf.

**Leonard Schmedding**

Was sind die technischen Durchbrüche, die du siehst? Du hast Chef angesprochen, ich denke, [ASICs](https://de.wikipedia.org/wiki/Anwendungsspezifische_integrierte_Schaltung), also auf Inference spezialisierte Chips, werden ein sehr wesentliches Thema für Geschwindigkeit sein. Was sind aus deiner Sicht die größten Bottlenecks im Hinblick auf Tokens pro Sekunde?

**Magnus Müller**

Bei Chef speziell ist die Accuracy für harte Browser-Use-Aufgaben leider noch nicht so gut. Das neue Modell können wir also noch nicht verwenden. Die Hauptdurchbrüche sind einmal natürlich Inference-optimierte [Mixture-of-Experts](https://en.wikipedia.org/wiki/Mixture_of_experts)-Modelle, bei denen du sehr viele Tokens pro Sekunde bekommst, 1.000 Tokens pro Sekunde, sehr gut. Aber das Hauptproblem ist: Manchmal haben wir Modelle wie [Qwen](https://qwenlm.github.io/), die viele Tokens pro Sekunde schaffen, und andere Modelle, die weniger schaffen, aber sehr viel schlauer darin sind, den Task zu Ende zu bringen. Die haben viel bessere Strategien gelernt, wie man Webseiten versteht und Aufgaben löst. Obwohl das eine dreimal schneller ist, ist das andere trotzdem viel schneller fertig, weil es pro Step viel effizienter arbeiten kann. Im Post-Training hast du also sehr viel Hebel, um schlauere Strategien zu lernen.

Auf unserer Seite, bei der Harness, haben wir aktuell Kontrolle darüber, wie wir das Modell arbeiten lassen. Und da gibt es sehr viele verschiedene Möglichkeiten. Wir können dem Modell zum Beispiel Helper-Funktionen wie Click, Type oder Scroll zur Verfügung stellen. Da haben wir immer einen Trade-off: Wir können diese Funktionen bereitstellen, dann kann es sie direkt callen und sich Arbeit sparen. Gleichzeitig schränken wir das Modell aber auch ein, weil unser Tool vielleicht nicht genau richtig für die Aktion funktioniert, die es eigentlich machen möchte. Wenn wir die Harness, also das Toolset, bauen, gibt es immer diesen Trade-off: wie viele Tools wir bereitstellen, wie diese Tools aufgebaut sein sollen und wie das Modell sie gleichzeitig verwenden kann. Manchmal kann es zum Beispiel fünf Felder gleichzeitig ausfüllen, also müssen wir in der Harness die Möglichkeit schaffen, fünf Felder gleichzeitig zu callen.

Sehr viel Leverage haben wir auch bei Skills pro Domain. Wenn du zum Beispiel auf [LinkedIn](https://www.linkedin.com/) etwas automatisierst, muss das Modell beim ersten Mal erst herausfinden, wie die UI funktioniert und was es dort alles gibt. Diese Explorationsphase, in der es die Website erkundet, braucht häufig die meiste Zeit. Sobald es weiß, wie die Website und die APIs funktionieren, kann es sie einfach nur noch callen. Was wir zum Beispiel machen: Wir speichern das Wissen über diese Webseite in Skill-Files, einfach [Markdown](https://de.wikipedia.org/wiki/Markdown)-Dateien, in denen wir beschreiben, was es gelernt hat. Beim nächsten Mal, wenn es auf die gleiche Domain kommt, kann es sie viel schneller erkunden.

**Leonard Schmedding**

Absolut. Ich habe bei euch sogar mal etwas zu [Loom](https://www.loom.com/) eingereicht. Bei Loom gibt es Ordner, in denen alle Videos landen, die ich per Screenrecording aufgenommen habe, und die wollte ich im Bulk herunterladen. Das war auch wieder ein Browser-Harness-Use-Case. Wie du schon sagst, hat es am längsten gedauert, ein paar Dutzend Minuten, die ganze Website-Struktur zu analysieren, aber am Ende hat es über ein paar Umwege geklappt, alle Videos im Batch von Loom herunterzuladen. Seitdem machen wir das auch intern: Wir haben eine riesige firmeninterne Skill-Library mit allen möglichen Browser-Use-Cases und den reverse-engineerten APIs. Das braucht aus meiner Sicht im Kern auch jedes Unternehmen da draußen, weil es ein riesiger Hebel ist, wenn deine Mitarbeitenden Zugriff auf solche Skills haben, die Tools damit viel effizienter verwalten können und selbst gar nicht mehr nachdenken müssen, weil die Agents schon von alleine erkennen, welche Fähigkeiten es braucht.

### 33:21 – Open Weights für Europa

**Leonard Schmedding**

Ich will dir eine Frage stellen, weil du gerade Open Source angesprochen hast. Da scharren natürlich unfassbar viele Kunden, auch von uns, mit den Hufen, weil sie datenschutztechnisch nicht einfach Astra Computer Use auf ihr ERP- oder Buchhaltungssystem loslassen können. Die warten förmlich darauf, dass die [Open-Weights](https://en.wikipedia.org/wiki/Open-weight_model)-Modelle auch gut im Computer Use werden. Wie siehst du diese Entwicklung? Sind die schon so weit, und falls nein, welche Entwicklung siehst du in dem Bereich?

**Magnus Müller**

Zuerst: Für viele Kunden in der EU und in Deutschland haben wir auch EU-Deployments, die man einfach verwenden kann, häufig zum Beispiel über Azure direkt mit den EU-Modellen. Aber im Open-Weights-Bereich geht zurzeit sehr viel ab. Letzte Woche kam zum Beispiel etwas von [Xiaomi](https://www.mi.com/), deren Modelle gefallen mir zurzeit sehr, das neue 2.6-Modell ist sehr gut. Die [Qwen](https://qwenlm.github.io/)-Modelle mit Qwen 3.8 sind für Browser Use aktuell schon sehr gut. Und dann das neue [DeepSeek](https://www.deepseek.com/) 4.1 Flash: Wenn du dir die [Pareto](https://de.wikipedia.org/wiki/Pareto-Optimum)-Kurve anschaust, also Kosten auf der X-Achse und Accuracy auf der Y-Achse, dann lag bisher immer Luna vorne. Luna hat die ganze Pareto-Frontier dominiert, war am billigsten und am besten, irgendwann kommt Astra, viel teurer, aber auch am besten, und alle anderen Modelle lagen darunter. DeepSeek 4.1 Flash war das erste Modell, das in der Gleichung Kosten gegen Accuracy besser war als Luna. Im Open-Source-Bereich sind sie also nicht weit dahinter. Gerade bei Kosten gegen Accuracy, für sehr repetitive Aufgaben, die du immer wieder laufen lässt, funktioniert das schon extrem gut.

**Leonard Schmedding**

Wenn du hier zuschaust, dann weißt du bereits, wie wertvoll es ist, immer am Puls der aktuellen Entwicklungen, KI-News, Updates und Trends zu sein. Das Problem ist jedoch, dass den meisten im Tagesgeschäft schlicht die Zeit fehlt. Viele schaffen es gar nicht, jedes dieser Videos zu schauen, und die allerwenigsten haben ein so großartiges Rechercheteam im Hintergrund wie ich, das den ganzen Tag nichts anderes tut, als die wichtigsten Updates herauszufiltern. Genau aus diesem Grund haben wir schon vor über einem Jahr den kostenfreien Everlast-AI-WhatsApp-Kanal ins Leben gerufen. Dort erhältst du zu 100 Prozent kostenfrei jeden Tag die Updates aus den Bereichen KI, Robotik und Zukunft, die bereits heute darüber entscheiden, was morgen Realität ist. Über [everlastwhatsapp.de](https://everlastwhatsapp.de) kannst du jetzt kostenfrei, anonym und ohne Anmeldung beitreten, oder suche einfach in deinen WhatsApp-Kanälen nach Everlast AI und tritt der Community bei, für tägliche Updates direkt auf dein Handy. Und damit zurück ins Video.

### 36:05 – Holt China auf?

**Leonard Schmedding**

Mich würde interessieren, wie du China siehst. Ich habe neulich einen sehr interessanten Blogpost von David Chang gelesen, einem chinesischen Investor, der vor Ort mit einigen Leuten in den chinesischen KI-Laboren gesprochen hat. Er sagte, der Grund, weshalb die US-Modelle bei agentischen Aufgaben so weit vorne liegen, ist, dass das Ökosystem hier deutlich offener ist als in China: öffentliche APIs, [MCPs](https://modelcontextprotocol.io/), auf denen Agents und Unternehmen trainieren können. Das habe ich auch vor Ort festgestellt: Einige scheitern zum Beispiel schon daran, [WeChat](https://www.wechat.com/) zu automatisieren, weil es dafür keine oder nur sehr begrenzte Schnittstellen gibt. Und das sei einer der Gründe, weshalb die US-Modelle beim agentischen Arbeiten und bei lang laufenden Aufgaben, die nicht nur auf einen Benchmark optimiert sind, so viel weiter vorne sind. Siehst du das auch als Vorteil der US-Modelle, und wie ist die Adoption von Browser Use in China, gerade weil es da noch spannender sein könnte, wenn man bei APIs so limitiert ist?

**Magnus Müller**

Ich würde sagen, die US-Modelle sind hauptsächlich wegen des Post-Trainings besser, also wegen des [Reinforcement-Learning](https://de.wikipedia.org/wiki/Best%C3%A4rkendes_Lernen)-Teils, bei dem sie in den letzten Jahren schon viel mehr Daten in Environments bekommen haben. Im Browser-Bereich brauchst du zum Beispiel ein Environment mit einer Aufgabe und einem Reward, bei dem du klar sagen kannst, ob die Aufgabe funktioniert hat oder nicht. Die US-Firmen haben schon viel mehr Geld in diese RL-Environments investiert, um dieses Post-Training zu machen, bei dem die Agenten lernen, Aufgaben über hunderte Steps sehr gut zu erledigen. Die chinesischen Firmen waren mit diesen Environments bisher ein bisschen hinten dran. Die sind sehr teuer, und sie haben nicht so viele eingekauft, aber das ändert sich gerade.

Ich habe zum Beispiel dieses Wochenende den Report von Xiaomi gelesen. Ich liebe diese chinesischen Firmen, weil sie einfach alles Open Source zur Verfügung stellen. Das ist so faszinierend: Bei den Labs hier sagen sie dir nicht mal, ob ihr Tag gut oder schlecht war, wenn du mit ihnen sprichst. Und die chinesischen Firmen stellen einfach den gesamten Report, wie sie alles erstellt haben, mit ihren ganzen Trainingsdaten Open Source zur Verfügung. Ich denke mir, das ist so cool, dass ich so einen Einblick bekomme, wie diese neuen Methoden zum Trainieren dieser Modelle funktionieren. Generell liebe ich das. Und es ist einfach nur ein Datenproblem, das aktuell sehr gut gelöst wird. Die Chinesen haben jetzt eine viel bessere Infrastruktur, um an solche Environments zu kommen. Viele Environments sind jetzt Open Source verfügbar. Es gibt Firmen, sogenannte Environment Companies, die diese Environments erstellen: Die Leute denken sich harte Aufgaben aus und erstellen diese synthetischen Environments. Nachdem sie sie verkauft haben, überlegen sie, was sie jetzt damit machen, und können sie vielleicht noch für einen geringeren Preis an chinesische Firmen verkaufen. Dadurch kommt jetzt sehr viel davon auch nach China. Ich merke schon, wie gut sie werden, und das wird dieses Jahr noch sehr gut gelöst.

**Leonard Schmedding**

Die haben ja sogar einen Livestream am Laufen, meine ich, Xiaomi, diesbezüglich.

### 39:16 – Kein Browser mehr

**Leonard Schmedding**

Was ist eigentlich aus den ganzen KI-Browsern geworden? Das wurde uns ja als großes Thema versprochen, mit [Atlas](https://openai.com/index/introducing-chatgpt-atlas/) und [Perplexity Comet](https://www.perplexity.ai/comet), von dem ich auch nichts mehr höre. Atlas wurde als Produkt ja einfach begraben. Braucht es das überhaupt noch? War das eigentlich Zeitverschwendung, zu komplex gedacht, weil man lieber einfach direkten Zugriff gibt?

**Magnus Müller**

Das ist sehr spannend. Das war vor eineinhalb Jahren, als Atlas herauskam, und mich haben damals ganz viele gefragt, ob das jetzt das Ende für Browser Use ist, weil Atlas jetzt alles macht. Würde uns das zerstören? Tatsächlich hat uns das einen sehr großen Schub gegeben, weil Leute zu uns kamen und gesagt haben: Bei euch kriegen wir das Gleiche wie bei Atlas, nur Open Source und kostenlos. Und ich glaube, jetzt nach eineinhalb Jahren kann ich sagen: Die Leute brauchen nicht noch einen neuen Browser, die brauchen einfach gar keinen Browser mehr. Wenn ich mir unser Team anschaue: Die Leute verwenden nicht mehr [Chrome](https://www.google.com/chrome/). Es ist nicht so, dass du einen neuen Browser hast, sondern du hast gar keinen Browser mehr und machst einfach alles mit deinem Agenten. Du promptest ihn, und die Entwicklung wird, glaube ich, dahin gehen, dass du gar nicht mehr erst promptest. Die neuesten Tools wie Instinct zeigen dir nicht mal mehr den Browser. Die zeigen dir vielleicht noch einen Screenshot, aber der Browser wird weg abstrahiert.

**Leonard Schmedding**

Wie ist das bei euch mit [Headless Browsern](https://de.wikipedia.org/wiki/Headless_Browser)? Ich kann für mich sprechen: Für die meisten Browser-Use-Cases, die ich habe, nutze ich SeleniumBase headless in [Chromium](https://www.chromium.org/). Das reicht mir vollkommen aus. Browser Harness nutze ich eher, wenn ich interne APIs reverse engineere, weil ich dann wirklich die Chrome-Session brauche. Ansonsten muss ich häufig gar nicht sehen, was die Agents da tun, und lasse sie lieber im Hintergrund in Headless-Chromium-Instanzen laufen. Geht das bei euch auch?

**Magnus Müller**

Ja, das haben wir lokal, aber besonders in der Cloud: Wir haben eine Cloud-Browser-Infrastruktur, die die Agents einfach verwenden können. Dann kannst du auch 100 Browser parallel nutzen und das extrem einfach und sehr billig hochskalieren, ohne dass du irgendetwas im Vordergrund sehen musst.

### 41:31 – Agent mit Kreditkarte

**Leonard Schmedding**

Wie ist das jetzt eigentlich mit dem Bezahlen? Du hast das Beispiel Flüge und Hotels buchen gebracht. Da muss ich als Mensch ja immer noch einschreiten, um am Ende zu zahlen. Ihr habt doch jetzt auch etwas gelauncht, mit Stripe zum Beispiel?

**Magnus Müller**

Wir hatten eine Aktion, bei der die Agents Kreditkarten bekommen, und auch in unserer App kriegt der Agent eine Kreditkarte und kann zum Beispiel den Checkout machen. Ich habe meiner Mutter damit zum Beispiel Blumen gekauft. Ein Prompt: Hier ist meine Adresse, bitte bestell meiner Mutter Blumen. Und am Ende kriegst du die E-Mail: Blumen bestellt, oder Kaffee bestellt, oder Flug gebucht. Das ging natürlich auch schon vorher, da haben die Leute einfach ihre Kreditkartennummer oder ihr Passwort in den Prompt geschrieben. Bei den Integrationen geht es jetzt hauptsächlich darum, das sicherer zu machen: offizielle Integrationen mit Stripe und [Link](https://link.com/), wo man die Kreditkarte verlinkt. Dann hat der Agent einfach ein Tool, sieht die Kreditkartennummer nicht direkt, sondern erstellt eine frische Kreditkarte mit temporärer Nummer, und das ist einfach sicherer. Ich merke, dass das Ökosystem drumherum immer besser ausgebaut wird. Aber von der Funktionalität her ist es am Ende eigentlich nur ein Formular, das man ausfüllt, wenn man eine Kreditkartennummer eingibt.

### 42:47 – Krypto für Agenten?

**Leonard Schmedding**

Lass uns da gerne mal ein bisschen tiefer in diese Agent Economy eintauchen, wenn Agenten wirklich selbst zahlen und Transaktionen ausführen. Man kann das weiterdenken, was Stripe ja unter anderem auch macht: Die haben in [Tempo](https://tempo.xyz/) investiert, eine Layer-1-[Blockchain](https://de.wikipedia.org/wiki/Blockchain), weil sie argumentieren, dass es bei tausenden Mikrotransaktionen gar nicht mehr sinnvoll ist, [Mastercard](https://www.mastercard.com/), [Visa](https://www.visa.com/) oder diese klassischen Zahlungsmethoden zu nutzen. Siehst du das auch so? Glaubst du, Krypto bekommt seine Daseinsberechtigung letztendlich über KI-Agenten?

**Magnus Müller**

Ich glaube nicht. Wir unterstützen bei uns, dass Leute mit [x402](https://www.x402.org/) bezahlen können, aber da kommt aktuell fast gar nichts rein. Die Leute haben Kreditkarten, syncen die mit Stripe, geben das ihrem Agenten, und dann funktioniert das. Aktuell sehe ich in den Trends, wie Leute uns bezahlen, nicht, dass sie anfangen würden, mehr mit Krypto zu bezahlen.

**Leonard Schmedding**

Die Argumentation wäre eben: Wenn es zum großen Teil gar keine Menschen mehr beim Einkaufen gibt, weil man das großteils an Agenten ausgelagert hat. Cloudflare hat ja dieses [Pay per Crawl](https://blog.cloudflare.com/introducing-pay-per-crawl/) eingeführt mit dem Argument: Wenn es gar keine Menschen mehr im Internet gibt, wollen wir anders verdienen. Und dann gibt es tausendmal mehr Mikrotransaktionen, die Menschen heute gar nicht ausführen würden, weil sich jeder Browser-Agent einen Artikel der [New York Times](https://www.nytimes.com/) zieht und dafür einen Cent an die New York Times zahlt. Für all diese Transaktionen macht es keinen Sinn, Mastercard und Visa zu verwenden. Kannst du dir so eine Welt vorstellen, in der der Mensch vollständig aus dem Einkaufen im Internet eliminiert wurde?

**Magnus Müller**

In unseren Usage-Daten sehe ich keinen Prompt wie: Bitte geh zur New York Times und lies die Zeitung für mich. Das ist keine der typischen Aufgaben, jedenfalls von den Use Cases her. Ich merke aktuell, die Entwicklung war so: Am Anfang [ChatGPT](https://chatgpt.com/), Text, und dann machst du irgendetwas damit. Jetzt hast du diese Agents, die Computer verwenden können und sehr autonom sind. Du gibst eine Idee rein, und dann machen sie das für dich. Wenn wir das weiterdenken: Der Agent kann alles machen, und wir sind jetzt einfach der Bottleneck in der Schleife, der die Idee reingibt und am Ende bestätigt. Wenn wir diese Entwicklung weiterdenken, wird es, glaube ich, immer mehr dahin gehen, dass die Agents automatisch laufen und alle Quellen für uns scannen: meine E-Mails, mein Slack, was auf X los ist. Und dann machen sie mir Vorschläge, was sie für mich tun sollen.

### 45:27 – Tinder für Agenten

**Magnus Müller**

Ich habe mir so ein internes Tool gebaut, das heißt Agency. Du kannst dir das vorstellen wie [Tinder](https://tinder.com/). Da schlagen mir die Agents immer vor, was sie für mich machen wollen. Zum Beispiel: Sollen sie dieses Support-Ticket so für mich beantworten? Dann sage ich ja. Sollen sie eine Integration in [Hermes Agent](https://nousresearch.com/) bauen? Ja. Sollen sie diese Nachricht an DeepMind schicken? Dann sage ich: Nee, die sieht komisch aus, bitte mach das anders. Das fühlt sich sehr interessant an, weil wir vorher mit den KI-Agenten den ganzen Tag mit [Context Switching](https://de.wikipedia.org/wiki/Kontextwechsel) beschäftigt waren. Wir wechseln unseren Fokus von E-Mail zu Slack zur ChatGPT-App, und wir suchen die ganze Zeit nach interessanten Informationen, auf die wir wieder antworten müssen, nach dem richtigen E-Mail-Thread. Den Hauptteil unserer Zeit verbringen wir aktuell mit Suchen.

Und wenn wir das umdrehen, dass die KI uns promptet, anstatt dass wir die KI prompten, und wir ihr einfach nur sagen, was unsere Wünsche sind, und sie uns basierend darauf Vorschläge macht, dann habe ich das Gefühl, dass dieses Context Switching bei mir sehr stark abgenommen hat. Es geht nur noch darum, Entscheidungen zu treffen: ja, nein, ja, nein. Und über die Zeit, gerade wenn es in Richtung kontinuierlicher KI geht, die lernt, was mir wichtig ist, die mit meinen Zielen, Träumen und Wünschen aligned ist, habe ich das Gefühl, dass das mehr und mehr auf Autopilot läuft. Sie braucht mich dann für viele Entscheidungen nicht mehr. Ich sage nicht mehr: Okay, das Support-Ticket ja, sondern sie beantwortet das Support-Ticket einfach in meiner Sprache, so wie ich es gerne hätte. Dadurch hast du mehr und mehr solche Loops, in denen die Agents einfach automatisch laufen können, um unsere Ziele zu erreichen, ohne dass wir noch in der Schleife sein müssen.

**Leonard Schmedding**

Es kommt nicht mehr darauf an, was du weißt. Das einzig Wichtige ist, wen du kennst. Das hat mir [Konstantin Guericke](https://en.wikipedia.org/wiki/Konstantin_Guericke), Mitgründer von LinkedIn, hier im Silicon Valley erzählt, und das stimmt. Genau das ist der Grund, weshalb unsere über 3.500 Kunden und unsere 19.000 Weiterbildungsteilnehmenden von [KI Lernen](https://kilernen.de/) dem breiten Markt immer zwei, drei Jahre voraus sind, und nicht zuletzt, weshalb wir mit Everlast AI dem Markt nachweislich die letzten Jahre immer zwei, drei Jahre voraus waren. Genau dieses Wissen des Silicon Valley, der Speerspitze der KI-Entwicklung, teile ich mit dir komplett kostenfrei seit über einem Jahr auf meinem [zweiten Kanal](https://www.youtube.com/channel/UCiKCgeGNFCoLF086q-Bl-HA). Die meisten kennen ihn gar nicht: Er heißt Leonard Schmedding. Schau einfach mal beim Leonard-Schmedding-Kanal vorbei, dort erhältst du komplett kostenfrei die Behind the Scenes und das Wissen frei heraus, ohne Skript, direkt aus dem Silicon Valley. Ich freue mich, dich dort wiederzusehen. Und damit zurück ins Video.

Das kann ich nur bestätigen. Ich habe selbst schon gute Entwickler erlebt, die irgendwann durch dieses permanente Context Switching überfordert sind, wenn du den ganzen Tag 10 oder 20 Sessions überwachst und gerade in mehreren Projekten arbeitest, zum Beispiel zehn Kundenprojekten parallel. Das ist challenging.

### 48:21 – Das geteilte Internet

**Leonard Schmedding**

Was mich noch interessieren würde, wenn wir bei der Agent Economy bleiben und langfristig denken, weil du gesagt hast: Turns out, KI-Browser braucht es nicht. Würde es nicht auch Sinn ergeben, dass man Browser Use an sich langfristig eigentlich nicht braucht, dass es nur eine Übergangsform ist? Wenn wir uns überlegen: Websites gibt es für zwei Zielgruppen, für Menschen mit möglichst schönem Design, und eine Website für Agents, aber ein Agent braucht kein Design. Es gibt ja erste Ideen, die Branche hat [MCP](https://modelcontextprotocol.io/) und das [Agent2Agent-Protokoll](https://a2a-protocol.org/) entwickelt, oder man stellt die Website komplett für Agents bereit. Eigentlich ist es ja unnötig, dass Agents per Browser Use auf eine menschenoptimierte Oberfläche zugreifen. Wäre es also nicht langfristig besser, das Internet komplett zweizuteilen, sodass man einmal die reine Agent Economy hat und für Menschen noch ein paar schöne Dashboards? Browser Use würde in dieser Welt ja eigentlich komplett wegfallen, oder?

**Magnus Müller**

Sehr interessant. Wie wird das Internet in der Zukunft aussehen, wenn wir Menschen nicht mehr im Internet sind? Ich finde das sehr spannend. Wenn wir das aus [First Principles](https://de.wikipedia.org/wiki/Erste_Prinzipien) heraus denken: Unsere gesamte Gesellschaft ist darauf aufgebaut, dass wir Menschen unsere Wünsche miteinander traden. Ich brauche vielleicht eine neue Hose, du hast eine neue Hose, wir werden verbunden, ich kriege die Hose. Ich möchte irgendwohin reisen, und jemand anderes ist bereit, mich dorthin zu fahren. Alles, was wir drumherum gebaut haben, Versicherungen, CRM-Portale, Dashboards, sind eigentlich alles Mittelmänner oder Mittelfrauen, um unsere Wünsche zu verbinden. Am Ende des Tages besteht die menschliche Gesellschaft einfach aus Wünschen zwischen Menschen, und der Rest sind Mittelmänner und Mittelfrauen, die Vertrauen aufbauen und das einfacher machen.

Wenn ich mir das Internet der Zukunft vorstelle, dann sind das Markdown-Files oder Skill-Files, in denen wir Menschen unsere Wünsche hinterlegt haben, in denen vielleicht mein Leben mitrecorded wird, in denen einfach klar ist, was meine Wünsche sind, was ich der Welt anbieten möchte und was ich von der Welt zurückbekommen möchte. Aktuell ist zum Beispiel mein Wunsch, dass Browser Use sehr groß wird und dass ich für alle Leute, die im Browser etwas automatisieren wollen, das automatisieren kann. Aber aktuell, wenn du etwas automatisieren möchtest, werden wir so verbunden: Ich poste vielleicht auf X, und du siehst diesen Post ganz zufällig. Das ist extrem ineffizient. Da ist wieder dieser Mittelsmann, der uns verbindet, bei dem ich versuche, Attention zu bekommen, und du versuchst, das Richtige für dich herauszuziehen. Ich glaube, im Internet der Zukunft wird dieser Human Intent, diese Wünsche verschiedener Menschen, viel einfacher und mit viel weniger Mittelmännern verbunden. Deine Wünsche sind klar, meine auch, und Agents sind einfach diejenigen, die unsere Wünsche miteinander verbinden, ohne hunderte Versicherungs-Mittelmänner, CRM-Portale, Portale zum Managen von Mitarbeitenden oder Portale zum Bestellen von was auch immer. Das sind für mich alles Mittelmänner, die da drumherum gebaut wurden, aber die braucht es eigentlich nicht, um menschliche Wünsche miteinander zu verbinden.

**Leonard Schmedding**

Das macht absolut Sinn. [Intention Economy](https://en.wikipedia.org/wiki/Intention_economy) wäre für mich der Begriff nach der [Attention Economy](https://en.wikipedia.org/wiki/Attention_economy): Es geht eigentlich darum, diese Intentionen seitens der KI-Agenten zu antizipieren und dann zu matchen. Da gibt es ja schon Projekte wie Project Deal von Anthropic, die das intern zumindest ansatzweise ausgetestet haben.

### 52:07 – Fehlt uns die Kreativität?

**Leonard Schmedding**

Mich interessiert: Welche Bottlenecks siehst du dann noch? Wir haben über Payment gesprochen, das ist sicherlich noch ein Thema, das aktuell nicht gelöst ist, wie auch immer das ausgeht. Ein weiteres Thema wäre die Verifikation: Woher weiß ich überhaupt, ob das ein Agent ist oder ein Mensch? Da gibt es Leute, die argumentieren, Agents bräuchten in irgendeiner Form eine digitale ID, genauso wie Menschen bei allem, was sie tun. Welche Bottlenecks siehst du noch in der Agent und Intention Economy, die gelöst werden müssen?

**Magnus Müller**

Aktuell habe ich das Gefühl, ich kann meinem Computer wirklich alles sagen und er macht das für mich. Der Weg vom Intent zur Realität ist also schon sehr weit. Aktuell braucht es noch eine Weile, die Zeitspanne, bis ich das in der Realität sehe, ist auf jeden Fall etwas, das wir lösen müssen, also die Geschwindigkeit. Eine andere Sache ist: Was sind eigentlich meine Intents? Ich habe jetzt Astra, du sagst IQ 150, ich kann ihm alles sagen, aber was sage ich ihm am Ende? Was soll ich denn sagen? Und das merke ich immer mehr als Bottleneck: dass uns einfach die Kreativität fehlt, was wir dieser [Superintelligenz](https://de.wikipedia.org/wiki/Superintelligenz) sagen sollen, was sie für uns tun soll. Das ist, würde ich sagen, eines der nächsten Key-Probleme, die wir lösen werden: dass wir Menschen unsere Kreativität dafür anregen können, was wir eigentlich haben wollen.

**Leonard Schmedding**

Das ist ein spannender Bottleneck. Das hat auch [Noam Brown](https://en.wikipedia.org/wiki/Noam_Brown) von OpenAI gesagt, der für die Reasoning-Modelle verantwortlich ist: dass es ihnen schwerfällt, überhaupt noch harte Probleme zu definieren, um die Modelle zu benchmarken. Wenn die Modelle die [Navier-Stokes-Gleichungen](https://de.wikipedia.org/wiki/Navier-Stokes-Gleichungen) lösen, ist es eine Herausforderung zu überlegen, welche harten Challenges man ihnen überhaupt noch gibt.

### 53:41 – Sauna mit Anthropic

**Leonard Schmedding**

Du lebst jetzt mitten im Herzen der Bay Area und hast regelmäßig Kontakt mit Anthropic und OpenAI, die sind regelmäßig bei euch. Wie denken die über diese Dinge nach? Welche Insights kannst du teilen, die man sonst in der Öffentlichkeit nicht zu hören bekommt? Sind die selbst überhaupt schon so weit, oder sind sie auch immer wieder überrascht von den Möglichkeiten, die auf den Markt kommen? Oder sind sie uns noch zwei, drei Jahre voraus gegenüber dem, was wir hier alle mitbekommen, in Deutschland sicherlich? Welchen Einblick hast du da?

**Magnus Müller**

Ich würde sagen, die sind nicht zwei Jahre in der Zukunft im Vergleich zu mir. Das ist eine sehr spannende Frage. Sie kommen sehr häufig abends vorbei, wir haben eine Sauna im Garten, und dann reden wir über Gott und die Welt, über neue Modelle, und das ist eigentlich sehr offen. Auch die Anthropic-Leute sagen: Oh, OpenAI hat heute ein gutes Modell gelauncht, was hältst du davon? Sie fragen häufig nach Feedback, nach Failure Cases, wo ihre Modelle versagen und was es braucht. Manchmal kommen sie zu unseren [Hackathons](https://de.wikipedia.org/wiki/Hackathon), bei denen wir neue Sachen bauen, und geben Feedback. Aber es ist nicht so, dass es da irgendwelche Secrets gibt. Das sind junge Leute wie du und ich. Man sieht das häufig so: Anthropic als Organisation ist so groß, aber die einzelnen Forschenden sind junge 25-Jährige, die gerne ein Problem lösen, die das Modell für Web Search besser machen wollen oder mehr Daten für Browser Use einkaufen. Es gibt da keine krassen Secrets, sondern es ist ein Problem, an dem alle zusammen ein bisschen arbeiten.

Der Hauptunterschied ist vielleicht die Skala, wenn sie von neuen Data Centern erzählen, die sie bauen, und wie viel Compute da reingeht. Da sind sie häufig schon in der Zukunft. Zum Beispiel hat [Elon](https://de.wikipedia.org/wiki/Elon_Musk) vor einigen Jahren hier sein [Colossus](https://en.wikipedia.org/wiki/Colossus_(supercomputer)) gebaut. Er hatte damals ungefähr 6 Milliarden für [xAI](https://x.ai/) geraised, eine richtig gute Seed-Runde, und davon wollte er 4 Milliarden in sein Data Center investieren. Die Leute haben gedacht: Bist du verrückt, du kannst doch nicht 4 Milliarden einfach in ein Data Center stecken. Aber er hat einfach daran geglaubt, dass der Compute-Bedarf in Zukunft komplett explodieren wird, und alles getan, um mehr Compute zu bekommen: mehr Data Center, Data Center leasen, alles, was geht. Also zu sehen, wie sich die Kurve entwickeln wird und was dann gebraucht wird, und das einige Jahre vor anderen, und dann voll mit allem, was er hat, darauf zu setzen. Und jetzt braucht jeder Compute, Anthropic geht zu ihm und fragt nach mehr Compute, und es rechnet sich zehnfach. Das finde ich so faszinierend, solche Leute hier zu haben, die die Zukunft aus First Principles analysieren, sehen, was gebraucht wird, und dann mit voller Überzeugung darauf setzen. Das ist auf jeden Fall etwas, das ich noch mehr lernen möchte.

**Leonard Schmedding**

Er hat ja auch diesen einen Twitter-Beitrag, in dem er schreibt: Schritt eins, kaufe eine Million [GPUs](https://de.wikipedia.org/wiki/Grafikprozessor), Schritt zwei, Fragezeichen, Schritt drei, make a shit ton of money. Das wird schon irgendwie passieren, dass man damit unglaublich viel Geld verdient, wenn man einfach diese GPUs hat.

### 57:06 – Kirche voller Agent-Bauer

**Leonard Schmedding**

Welche Vorteile siehst du im Silicon Valley, in [San Francisco](https://de.wikipedia.org/wiki/San_Francisco)? Du kommst ja auch aus Deutschland, und ihr habt euch bewusst dafür entschieden, euch mit Browser Use hier anzusiedeln. Wieso überhaupt?

**Magnus Müller**

Ich könnte zu Hause sitzen und allein für mich beten, oder ich könnte am Sonntag in die Kirche gehen, wo all die anderen Gläubigen sind. Ähnlich fühlt sich das hier an. Im Silicon Valley sind all die Gläubigen der Agent-Entwicklung. Selbst wenn wir hier am Sonntag wirklich in die Kirche gehen, und das haben wir einige Male gemacht, habe ich danach jedes Mal jemanden getroffen, der an AI-Agents arbeitet. Ich war zehnmal dort, und jedes Mal habe ich jemanden getroffen, der an AI-Agents arbeitet. Es ist einfach jeder hier, und ich liebe das, wenn die Leute vorbeikommen und mir erzählen. Aber es ist nicht so, dass sie mir irgendwelche Geheimnisse erzählen, die jemand zu Hause auf X nicht sehen würde. Wir machen in der Sauna keine magischen Sachen, wir reden über ganz normale Dinge, über Gott und die Welt. Es gibt da keine Secrets.

Es geht eher darum, das Bewusstsein zu haben, dass sich alles in deinem Kopf darum dreht, dass du vollkommen in diese Welt eintauchst und es sich einfach normal anfühlt: Ein neues Astra-Modell kommt raus, und du hast am gleichen Tag natürlich den Benchmark gemacht, und alle im kompletten Office verwenden das neueste Modell. Ein neues Modell wie Chef kommt raus, und direkt gibt es eine neue Open-Source-Library mit 20.000 Stars, die wir gebaut haben. Es fühlt sich einfach normal an. Ich glaube, das ist der Hauptpunkt: Du bist nicht mehr wie zu Hause in meinem Dorf mit 500 Leuten und 5.000 Kühen komplett der Außenseiter, sondern das ist hier einfach komplett normal. Ich glaube, das ist der Hauptunterschied.

**Leonard Schmedding**

Absolut. Wir stellen auch laufend AI-Developer bei uns im Unternehmen ein, ich führe demnach sehr viele Bewerbungsgespräche, und ich bin immer wieder überrascht: Die Leute nennen als Vorteil, warum sie bei Everlast anfangen wollen, dass wir Zugriff auf die neuesten Modelle geben, Unlimited Tokens und so weiter. Sie sagen, das sei etwas komplett Besonderes, und ich denke mir: Wie kann das etwas Besonderes sein? Das muss doch eigentlich normal sein, dass du als Developer Zugriff auf diese Modelle hast. In Deutschland ist das nicht normal. 99 Prozent der Unternehmen stellen selbst Softwareentwicklern teilweise noch nicht mal [GitHub Copilot](https://github.com/features/copilot) zur Verfügung. Das ist schon Wahnsinn. Eigentlich müsste das für alle da draußen Normalität sein.

### 59:29 – KI, die dich kennt

**Leonard Schmedding**

Was siehst du denn noch für Trends im Hinblick auf Browser Use, Computer Use und allgemein die AI-Agent-Entwicklung für 2027? Gibt es konkrete Trends oder Durchbrüche, die jetzt noch nicht da sind, aber für dich schon absehbar sind?

**Magnus Müller**

Ich glaube, einer der Hauptpunkte für nächstes Jahr ist, das [Alignment](https://de.wikipedia.org/wiki/AI_Alignment) mit meinen persönlichen Interessen und Werten zu lösen. Du hast in deinem Leben sicher schon tausende Prompts an Codex, ChatGPT, Claude Code und wen auch immer gesendet, aber irgendwie ist das KI-Modell immer wieder frisch, muss sich wieder an dich anpassen, und du musst ihm wieder alles erzählen. Rein theoretisch hast du jetzt jemanden, der schlauer ist als du und alles für dich machen kann. Und du hast ihm schon tausendmal gesagt, was dir eigentlich wichtig ist. Rein theoretisch sollte er wissen, was dir wichtig ist, und es dir vorschlagen können oder es eines Tages einfach für dich machen, ohne dass du daneben sitzt. Das nennen wir vielleicht [kontinuierliches Lernen](https://en.wikipedia.org/wiki/Continual_learning): dass sich das KI-Modell an dich anpasst, einfach für dich da ist und alles über dich kennt, also dein ganzes Leben, deine Interessen, deine Werte. Ich glaube, das wird nächstes Jahr sehr wichtig, denn sobald du das löst, werden die Leute das einfach auf Autopilot laufen lassen.

**Leonard Schmedding**

Das ist spannend, weil man das jetzt eigentlich auch schon in Ansätzen sieht, mit Meta, die durch die ganzen [Facebook](https://www.facebook.com/)-, Instagram- und WhatsApp-Daten sicherlich einen gewissen Vorteil haben, die Personalisierung zu lösen. Und [Sebastian Raschka](https://sebastianraschka.com/), mit dem ich neulich gesprochen habe, sagte auch, dass Computer Use 2027 gelöst sein wird. Ihr beschäftigt euch so lange damit, für euch ist das wahrscheinlich gar nichts Besonderes mehr, aber ich kann mir vorstellen, dass das einer der größten Meta-Trends für 2027 ist: dass die Leute breitflächig verstehen, ich kann wirklich einfach alles lösen, ich brauche keine öffentlichen APIs, MCPs und so weiter mehr. Was passiert dann?

**Magnus Müller**

Genau, und dann ist der einzige Bottleneck: Welche Prompts geben wir denn?

**Leonard Schmedding**

Genau.

**Magnus Müller**

Und das ist ein wirklicher Bottleneck, die Kreativität, was wir ihm eigentlich sagen können. Ich glaube, dafür wird es auch immer mehr Lösungen geben, bei denen die KI uns Dinge vorschlägt. Und sobald wir die Vorschläge mögen und sagen, eigentlich gefällt mir jeder Vorschlag sehr gut, dann wird es sehr schnell gehen: Okay, dann mach doch einfach, und frag mich auch nicht mehr. Dafür wird es dann vielleicht neue Tools geben. Aktuell passiert in der Interaktion sehr viel über Text, also ChatGPT, Codex, jeder Output ist Text. Ich glaube, das wird nicht die Interaktion der Zukunft sein. Ich glaube, sie wird sehr viel visueller sein, mit richtig guten Grafiken und Videos, wie auf einer Social-Media-Plattform, die dir immer Sachen vorschlägt, die sie als Nächstes für dich machen möchte, sodass du mit kurzen Clips oder was auch immer extrem schnell verstehen kannst, was sie jetzt für dich tun möchte.

Und wenn du das weiterdenkst: Wenn die Agents dann alleine sind und du die ganze Zeit ja sagst, dann können sie es auch direkt machen. Und dann ist die Frage: Was machen wir dann? Können wir dann raus und Volleyball spielen? Ich denke mir: Die meisten Aufgaben, die ich am Computer mache, sind einfach Copy-Pasting oder einem Agenten irgendwo Zugriff zu geben. Ich glaube, in 50 Jahren wird man zurückschauen und fragen: Wie, du hast das gemacht, du hast Copy-Paste gemacht oder den Agenten selbst aufgesetzt? Ich glaube, die werden auf diese Aufgaben, die wir aktuell am Computer machen, herabschauen und denken: Wie, du hast das noch selbst gemacht?

**Leonard Schmedding**

Absolut. Ideen, überhaupt noch Probleme zu definieren, werden zum Bottleneck werden. Was jetzt aber trotzdem noch wirklich ein goldener Moment ist: Der Großteil der Masse hat das noch nicht im Ansatz verstanden. Die Themen, über die du heute gesprochen hast, da sind die meisten überhaupt nicht so weit. Demnach ergeben sich für mich gerade die größten Chancen für alle, die eine App-Idee haben, die schon immer mal etwas umsetzen wollten, aber gehandicapt waren, weil sie nicht programmieren konnten oder nicht ewig Dokumentationen lesen wollten. Was kannst du abschließend den Leuten da draußen mitgeben, die eine eigene App bauen wollen oder schon gebaut haben und jetzt überlegen, wie es weitergeht oder ob sie das überhaupt machen sollen? Wir haben hier sehr viele Zuschauer, die genau an diesem Punkt sind, auch Investoren, die ständig solche Leute mit einer guten App suchen, in die man investieren kann. Was ist dein abschließender Appell an die Leute da draußen?

**Magnus Müller**

Am einfachsten ist es, wenn man sich mit Leuten umgibt, bei denen das normal ist. Am Anfang gefällt es dir vielleicht, der Außenseiter zu sein, der Nerd, ein bisschen herauszustechen, dein eigenes Leben zu machen und gegen den Strom zu schwimmen. Aber wenn du generell sehr viel Erfolg damit haben und das sehr langfristig machen möchtest, dann ist das Einfachste, dir Leute zu suchen, bei denen es einfach normal ist, dass du Apps baust, die neuesten Apps baust und die neuesten Sachen integrierst. Ich glaube, so lernt man am einfachsten. Auch hier ist es einfach normal: Gregor sieht etwas auf X und verwendet es. Also beschäftige dich mit dem Thema, ob auf X oder mit Freunden, so tief wie möglich, sodass es sich für dich einfach normal anfühlt, so zu leben, wie du leben möchtest.

**Leonard Schmedding**

Ich finde es auch wirklich beeindruckend, wenn ich mir euch anschaue: Ihr seid vier, fünf Leute, hast du gesagt, und ihr seid in der Szene schon sehr bekannt. Jeder, der sich ein bisschen tiefer mit den Themen beschäftigt, kennt euch. Und das mit vier, fünf Leuten hier aus San Francisco heraus aufzubauen, ist schon beeindruckend. Das will ich wirklich mal sagen. Es zeigt aber auch: Man braucht heute kein Riesenteam von 100 oder 200 Leuten mehr, um eine erfolgreiche Software zu bauen.

**Magnus Müller**

Manchmal ist das sogar hinderlich. Wenn du mehr Leute hast und versuchst, Dinge auszulagern, hast du häufig ein Kontextproblem. Wenn die Agents alles machen können, ist das Alignment mit Agents viel einfacher als das Alignment mit Menschen. Das fühlt sich häufig so an, gerade wenn man Sachen parallelisiert. Und auch Dinge, bei denen du vorher eine Hemmschwelle hattest, dich vielleicht nicht getraut oder nicht gewusst hast, wie: Das geht jetzt einfach, die Agents sind für dich da und können das für dich machen und dich unterstützen. Es gibt keine Ausreden mehr, um nichts zu bauen, würde ich sagen, weil du alles machen kannst.

### 1:05:59 – Start mit Browser Harness

**Leonard Schmedding**

Was ist jetzt der beste Start für die Leute? Ihr seid ja Open Source, man kann also kostenlos einfach mal loslegen, mit Browser Harness zum Beispiel. Was ist dein abschließender Rat, wenn jemand sagt, ich will sofort mit Browser Use loslegen: Was sollte man sich herunterladen, wo muss man hin?

**Magnus Müller**

Ich würde es lieben, wenn ihr die Magie von [Browser Harness](https://github.com/browser-use/browser-harness) fühlen könnt. Ich würde mit Browser Harness anfangen. Sag einfach deinem Claude Code oder deinem Codex: Nutze Browser Harness. Und dann überleg dir, welche Sachen du eigentlich im Browser machst, wo du eigentlich Zeit verbringst. Wahrscheinlich ist das etwas, worüber sonst keiner nachdenken möchte, wahrscheinlich etwas, worüber ich noch nie nachgedacht habe. Das kannst du einfach aufsetzen und testen. Das kann sein, ein Formular auszufüllen, oder tausende Links aus dem Internet zu scrapen. Versuche einfach mal, das dem Agenten mit Browser Harness zu sagen, und schau, welche Magie du fühlen kannst.

**Leonard Schmedding**

Absolut, wir werden das Ganze unter dem Video verlinken. Schreibt auch mal in die Kommentare, welche Fragen ihr noch habt und ob euch ein tiefergehendes Video interessiert. Ich denke, wir können sicherlich einige Videos machen, in denen wir in der Praxis zeigen, wie man Browser Use, Computer Use und das Reverse Engineering interner APIs wirklich einsetzt. Schreibt das also mal in die Kommentare. Magnus, vielen Dank noch mal für die spannenden Einblicke und für die Einladung hierher, und gerne bis zum nächsten Mal.

**Magnus Müller**

Vielen Dank, hat mich riesig gefreut.

---

Quelle: https://www.youtube.com/watch?v=a-IkqL0b17w
