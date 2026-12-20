---
title: "Samstagmorgen, 100 % Verbrauch: Was mich der OpenCode-Vorfall über API-Key-Sicherheit lehrt"
description: Gestohlene API-Keys, ein Distillation-Angriff und ungepatchtes PHP. Acht praktische Schritte, damit der Schaden klein bleibt, wenn ein Key abfließt.
author: Maik
written_by: 80% human
status: published
type: seedling
category: KI
aliases:
  - API-Key-Sicherheit
  - OpenCode-Vorfall
tags:
  - sicherheit
  - api-keys
  - opencode
  - llm
  - open-source
  - local-first
language: de
translation: 20261220_api-key-security-after-opencode
source:
related:
  - "[[20261003_opencode-academic-cloud]]"
created: 2026-12-20
modified: 2026-12-20
version: v01
---

# Samstagmorgen, 100 % Verbrauch: Was mich der OpenCode-Vorfall über API-Key-Sicherheit lehrt

## Einleitung

Stellen wir uns eine Entwicklerin oder einen Entwickler an einem ruhigen Samstagmorgen vor. Der Duft von frischem Kaffee zieht durch die Küche. Der Laptop ist noch zugeklappt, das Handy summt einmal. Dann noch einmal. Dann ein drittes Mal.

Die erste Nachricht lautet: _„Sie haben 80 % Ihres monatlichen Kontingents erreicht."_ Die zweite meldet 100 %. Die dritte ist eine Rechnung.

Über Nacht hat niemand den Laptop angefasst. Kein Agent wurde laufen gelassen, keine vergessene Schleife, kein außer Kontrolle geratenes Skript. Und doch hat die ganze Nacht über etwas den API-Key benutzt, einem Frontier-Modell schwierige Fragen gestellt, eine nach der anderen, in Endlosschleifen, wie ein Bot-Schwarm, der nie schläft.

Ungefähr so sind im Oktober 2026 einige OpenCode-Nutzende aufgewacht. Ich denke immer wieder darüber nach, denn es hätte leicht mich treffen können.

## Warum sollte jemand ein Open-Source-Coding-Tool angreifen?

Warum OpenCode? Es ist keine Bank. Das war mein erster Gedanke.

API-Keys sind die eigentliche Währung der KI-Welt. Ein Schlüssel zu einem Frontier-Modell oder zu einem Vermittler wie OpenCode, der Zugang zu einer ganzen Reihe von Modellen bietet, ist wie eine Prepaid-Karte, die jeder benutzen kann. Gestohlene Keys lassen sich weiterverkaufen, für teure Workloads auf fremde Kosten nutzen oder mit erbeuteten Zahlungsdaten und Tokens kombinieren.

OpenCode brachte den Vorfall mit einem „groß angelegten Distillation-Angriff" in Verbindung. Das heißt: Man stellt einem starken Modell komplexe Fragen, zeichnet seine detaillierten Begründungen auf und trainiert mit diesen Antworten ein günstigeres eigenes Modell. Was sonst ein Vermögen an API-Gebühren kostet, lässt sich so skalieren, und jemand anderes zahlt die Rechnung. Fairerweise hat OpenCode nicht im Detail erklärt, wie der Einbruch und der Distillation-Angriff zusammenhängen oder ob dahinter organisierte Kriminalität oder ein Schwarzmarkt steckt. Das wirtschaftliche Motiv liegt aber auf der Hand.

Angreifer suchen dort nach Beute, wo die wertvollsten Dinge liegen und wo sich ein Leck leicht ausnutzen lässt. OpenCode hat nicht den ummauerten Garten und die hauseigene KI-Infrastruktur der großen Plattformen. Sein Wert ist die Plattform selbst, die Tausende Menschen verbindet und Zugang zu einer Reihe leistungsfähiger Modelle bietet. Ja, und sobald diese Keys auf einem Server gesammelt waren, wurde dieser Server zu einem sehr attraktiven Ziel.

OpenCode lässt sich nicht als Einzelfall betrachten. Wenige Tage später erlebte PHP seinen eigenen Weckruf: PHP2Shell, zwei Schwachstellen, die es Angreifern erlauben, Server ohne Anmeldung zu übernehmen, und die Versionen betreffen, die mehr als ein Jahrzehnt zurückreichen. Der Mechanismus ist ein anderer, das Muster ist dasselbe. Eine einzige offene Komponente steckt unter Millionen von Servern, das unterfinanzierte PHP-Entwicklungsteam trägt eine enorme Verantwortung, und alte Versionen laufen weiter an Orten, an denen sie niemand mehr überprüfen kann. Open Source ist nicht deshalb eine attraktive Beute, weil es schwächer wäre, sondern weil es _überall_ steckt und weil so viel davon auf so wenigen Schultern ruht.

## Was ich daraus mitnehme

Das könnte bedeuten, dass wir nach mehr Local-first-Strategien suchen sollten, und ich gehöre zu dieser Gruppe. Aber **local-first heißt nicht automatisch sicher.** Der eigentliche Haken an dieser Geschichte ist, dass sie die Verantwortung zu mir verlagert. Im Folgenden einige vorläufige Gedanken dazu, was ich aus dem Vorfall lernen kann. Ich habe sie gemeinsam mit Claude entwickelt, um mein Wissen als nicht-technische Person zu erweitern, die sich um Datensicherheit sorgt.

**1. Eine Inventur meiner Keys machen**

- Eine einfache Tabelle mit diesen Spalten anlegen: _Key-Name, Anbieter, Speicherort, nutzendes Tool, erstellt am, Ausgabenlimit_.
- Die naheliegenden Orte durchgehen: Editor-Einstellungen, Konfigurationsdateien von Agenten, `.env`-Dateien, Shell-Profile (`.zshrc`, `.bashrc`), Browser-Erweiterungen und Web-Tools, bei denen ich mich angemeldet habe.
- Meine Projektordner und Repos mit einem Secret-Scanner wie _gitleaks_ oder _trufflehog_ durchsuchen, um Keys zu finden, die ich zu verstecken vergessen habe.
- Jeden Key löschen, den ich nicht erklären kann.
- ✅ Erledigt, wenn: jeder aktive Key eine Zeile in der Tabelle hat und die Tabelle keine Unbekannten enthält.

**2. Keys lokal und aus gemeinsamen Orten heraushalten**

- Vorsicht, bevor ich einen Key in einen Webdienst eingebe, und fragen: _Funktioniert dieses Tool auch mit einer lokalen Konfiguration?_ Wenn ja, diese nutzen.
- Keys in einem Passwortmanager oder im System-Schlüsselbund speichern, nicht in Klartext-Notizen auf meinem Rechner.
- `.env` in jedem Projekt in die `.gitignore` aufnehmen und Keys nie in Chats, Issues, Formulare oder Screenshots einfügen.
- Wenn ein Key jemals in einem Repo oder Chat aufgetaucht ist, ihn widerrufen, auch wenn ich die Nachricht gelöscht habe.
- ✅ Erledigt, wenn: kein Key von mir auf einem Server eines Dritten liegt, es sei denn, ich brauche ihn dort.

**3. Altsysteme endgültig abschalten**

- Alles auflisten, was ich je eingerichtet habe: VPS-Instanzen, Testumgebungen, alte Domains, Cloud-Projekte, Testkonten.
- Für jedes entscheiden: _behalten und pflegen_ oder _löschen_. „Später" ist keine Option.
- Beim Löschen: Keys widerrufen, Daten löschen, das Konto schließen und DNS-Einträge entfernen.
- Mir eine Erinnerung im Kalender setzen, diese Prüfung einmal im Jahr zu wiederholen.
- ✅ Erledigt, wenn: alles, was noch läuft, einen Grund zum Laufen hat und jemanden (mich), der sich darum kümmert.

**4. Den Schaden durch Limits begrenzen**

- Die Abrechnungseinstellungen jedes genutzten KI-Anbieters öffnen und auf Prepaid-Guthaben umstellen oder, wo angeboten, ein hartes Ausgabenlimit setzen.
- Nutzungswarnungen bei 50 % und 80 % meiner üblichen Ausgaben einrichten.
- Das Limit mit der Frage festlegen: _Was bin ich bereit zu verlieren, wenn dieser Key heute Nacht abfließt?_
- ✅ Erledigt, wenn: kein Key von mir an eine unbegrenzte Abrechnung gekoppelt ist.

**5. Meinen roten Knopf bauen, bevor ich ihn brauche**

- Eine einseitige Notiz im Passwortmanager anlegen, die jeden Anbieter mit einem direkten Link zu dessen Seite zum Widerrufen von Keys aufführt.
- Aufschreiben, wie ich laufende Agenten stoppe: welche Prozesse, welche Server, welche geplanten Aufgaben.
- Einen Testlauf machen: einen Key widerrufen, ersetzen und die Zeit stoppen.
- ✅ Erledigt, wenn: ich jeden Key in unter fünf Minuten widerrufen kann, auch vom Handy aus.

**6. Einen Key pro Aufgabe und mehr als einen Anbieter nutzen**

- Für jedes Tool und Projekt einen eigenen Key erstellen und so benennen, dass ich ihn erkenne (z. B. `opencode-laptop-blog`).
- Sicherstellen, dass ich mindestens einen alternativen Anbieter oder ein lokales Modell eingerichtet habe, damit ein widerrufener Key nicht meine gesamte Arbeit lahmlegt.
- ✅ Erledigt, wenn: das Widerrufen eines einzelnen Keys nur eine einzige Sache lahmlegt.

**7. Agenten nur den nötigen Zugriff geben**

- Vor der Installation eines Agenten prüfen, worauf er zugreifen kann: Dateien, Terminal, Netzwerk, Zugangsdaten.
- Agenten in einem Projektordner laufen lassen, nicht im Home-Verzeichnis, und die Rückfragen zu Berechtigungen nutzen, statt sie abzuschalten.
- Agenten, Plugins und Erweiterungen entfernen, die ich nicht mehr verwende.
- ✅ Erledigt, wenn: ich jemand anderem erklären könnte, was jeder Agent auf meinem Rechner darf.

**8. Patchen, was ich betreibe**

- Die Open-Source-Software auflisten, die offen erreichbar auf meinen Servern läuft (PHP, CMS, Plugins, Bibliotheken).
- Sicherheitsmeldungen zu jeder Komponente abonnieren oder automatische Sicherheitsupdates aktivieren.
- Versionen ersetzen, die keine Updates mehr erhalten, statt zu hoffen, dass sie niemand bemerkt.
- ✅ Erledigt, wenn: nichts, was ich betreibe, auf einer nicht mehr unterstützten Version läuft.

---

## Samstagmorgen, ein paar Wochen später

Zurück zu diesem Samstagmorgen. Derselbe Kaffee, dieselbe ruhige Küche, und das Handy summt einmal.

Diesmal steht dort: _„Ihr Key für Projekt X hat sein Prepaid-Limit von 10 Euro (oder das 5-Stunden-Limit Ihres Abonnements) erreicht und wird nun pausiert."_

Vielleicht ist das ein Agent, den ich vergessen habe zu stoppen. Vielleicht ist es etwas Schlimmeres. So oder so: Der Key ist begrenzt, er ist nur einer von mehreren, und ich weiß genau, wo ich ihn widerrufen kann. Ich trinke erst meinen Kaffee aus und erledige den Rest später.

Sicherheit heißt nicht, jedes kleine Loch zu schließen. Sie heißt, dass der Schaden klein bleibt, wenn eines offen ist, und dass ich weiß, wo meine Keys sind, auch die, die ich in einer alten Schublade vergessen habe.
