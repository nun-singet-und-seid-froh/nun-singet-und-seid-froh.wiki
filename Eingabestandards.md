<!-- % Eingabestandards Version 1.0 -->

Dies sind die Standards, nach denen Dateien für *Nun singet und seid froh* eingegeben werden. Davon zu unterscheiden sind die eigens dargelegten *Editionsrichtlinien*, die klären, welchen Kriterien das fertige Notenbild genügen soll. Die Einhaltung der hier dargelegten Eingabestandards ist aus zwei Gründen essentiell wichtig für die Zusammenarbeit an der Edition:

1. Die Standards gewährleisten eine größtmögliche Automatisierung. Zwischen der reinen Eingabe und der Ausgabe, wie sie die Nutzerinnen der Edition zu Gesicht bekommen, stehen sehr viele Zwischenschritte: Die Eingabedateien müssen zu pdf- und midi-Dateien prozessiert werden. Diese Dateien müssen einheitlich benannt werden. Für jedes Stück muss eine Unterseite im wiki angelegt werden, das die entsprechenden Metadaten repräsentiert. All diese Aufgaben von Hand zu erledigen, wäre ein erheblicher Mehraufwand. Damit die automatisierte Erledigung dieser Aufgaben fehlerfrei funktioniert, muss die Eingabe gemäß den Standards strukturiert sein.

2. Die Standards erhöhen die Lesbarkeit der Eingabedateien für menschliche Leser. Fehler bei der Eingabe sind unvermeidlich. Jede Eingabedatei muss mehrmals Korrektur gelesen werden. Die Einhaltung der Standards erleichtert diese Arbeit und macht das Korrekturlessen nicht nur angenehmer und schneller, sondern reduziert auch die Fehler.

Darüber hinaus reduzieren sie die Fehleranfälligkeit der Eingabe.

Um mit der Eingabe von Noten anfangen zu können, ist es noch nicht notwendig, dass Du Dir die komplett durchliest. Hier werden zum Teil auch sehr spezielle Fragen geklärt, die nur selten auftauchen. Die Standards zur Ordnerstruktur, zur Verwendung der Templates und zur Eingabe der `voices.aly` und `lyrix.aly` solltest Du Dir aber in jedem Fall vergegenwärtigen. 

# Ordnerstruktur
Jedes musikalische Werk einen eigenen Ordner, der seinerseits im Ordner *works* abgelegt ist. Die Benennung des Im Ordner liegen alle Dateien, die für die benötigt werden: 

+ `score.ly` - Diese Datei enthält das "Skelett" des Satzes, also die Anzahl, Anordnung und Namen der Stimmen. Durch Komipilierung dieser Datei mit LilyPond entstehen die pdf- und midi-Dateien, die wir letztlich veröffentlichen.
+ `voices.aly` - Diese Datei enthält alle Informationen zu den einzelnen Stimmen.
+ `lyrix.aly` - Diese Datei enthält alle Informationen zum Text 
+ `meta.aly` - Diese Datei enthält die Metadaten des Werkes. Dazu zählen Titel, Komponist\*in, Textdichter\*in,, aber auch Daten, die später in der, wie etwa 
+ `wikify.py` - Diese in der Programmiersprache python erzeugt die Wikiseite für das Werk.
+ `Makefile` - Diese Datei enthält die Anweisungen (für den Computer), nach denen die Kompilationsschritte ausgeführt werden.

Die Dateiendng `*.ly` kennzeichnet Lilypond-Dateien, die Endung `*.aly` steht für "auxiliary lilypondfile"; damit werden solche Dateien bezeichnet, die zwar Lilypond-Code enthalten, aber nicht separat kompiliert werden (sondern letztlich in `score.ly` eingebunden werden)

# Die Richtlinien bei der Eingabe der Daten

Wenn ein neues Werk gestartet wird, werden *alle* Dateien aus vorgefertigten Formatvorlagen, sog. *Templates* erstellt. Ist für ein musikalisches Werk noch kein passendes Template vorhanden, muss es erstellt werden. (Wie das geht, steht weiter unten; Mit dem Voranschreiten der Edition werden aber die Fälle, in denen das nötig wird, immer seltener werden.) Nur in äußerst seltenen Ausnahmefällen – wenn wir davon ausgehen, dass das zu erstellende Template ein Unikat wäre – verzichten wir auf die Erstellung eines Templates. 

## score.ly

Die score.ly wird im Wesentlichen unverändert aus dem Template übernommen. Entscheidend ist hier vor Allem die Auswahl des richtigen Templates, die sich nach den musikalischen Gegebenheiten des Werks richtet. Die Templates sind nach verschiedenen Kriterien differenziert:

1. Anzahl und Art der Stimmen, also etwa:
	+ SATB für den vierstimmigen gemischten Chor
	+ SSAATTBB für den achtstimmigen gemischten Chor
	+ SATBSATB für den doppelchörigen gemischten Chor
	+ SSAA für einen entsprechend besetzten vierstimmigen Frauenchor
	+ etc.
2. Textverteilung:
	+ *synchron* Haben alle Stimmen die gleiche Textverteilung, dann können mehrere Stimmen (etwa Sopran und Alt bzw. Tenor und Bass im vierstimmigen gemischten Chor) in ein System geschrieben werden und alle erhalten der Text wird nur einmal abgedruckt.
	+ *asynchron* Sind die Stimmen nicht, oder haben verschiedene Textverteilung, dann erhält jede Stimme ein eigenes System und der Text zu jeder Stimme wird separat abgedruckt.
3. Art des Stücks:
	+ *mensural* für Stücke in Mensualnotation. Das sind Stücke, bei denen ursprünglich keine Taktstriche verwendet wurden. Musikalisch korrelliert diese damit, dass es für Stücke aus der Zeit der Mensuralnotation nicht ungewöhnlich ist, dass Note über Taktgrenzen hinweg dauern, was nur als Ausnahme vorkommt und dann mit klingenden . In der Mensuralnotation wird eine über die Taktgrenze hinausgehende Note nicht als klingende Note geschrieben, sondern in ihrem vollen Wert ausgeschrieben. In einem Vier-Viertel-Takt würde folgendes also etwa folgendermaßen eingegeben weren
	+ Mensuralnotation: c2 c1
	+ moderne Notation: c2 c2~ c2 (Die Tilde zeigt LilyPond an, dass die Note klingend ist. Lilypond erzeugt dann automatisch einen Hatebogen, verteilt den Text entsprechend und lässt den Ton in der midi-Datei klingen.)

 

## Trennung der Informationen

1. Die Melodie- und die Stil- (Artikulation und Dynamik) Informationen jeder Stimme werden in separaten Variablen in der Datei *voices.aly* abgelegt. Diese Variablen werden nach dem Schema *\<STIMMNAME\>\_tune* und *\<STIMMNAME\>\_style* benannt, also etwa *tenii_tune* für die Melodie des zweiten Tenors.

2. Die Melodie- und Stilinformationen werden in der Variable *<STIMMNAME>_voice* zusammengeführt, exemplarisch für den Tenor 2:

		tenii_voice = << 
			\tenii_tune
			\tenii_style
		>>

3. Die Informationen zum Text, der innerhalb der System im Notenbild auftauchen soll, wird in "lyrix.aly" abespeichert. 

4. Der Text, der unter, wird in der Variable *stanzas* in lyrix.ly abgelegt.

## voices.aly - Eingabe der Melodieinformationen

## lyrix.aly

## meta.aly


# Der Aufbau der einzelnen Dateien - Erstellung von Templates
# Präambel

Jede lilypond-Datei (`*.ly`, `*.aly`) beginnt mit folgendem Text:

		%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
		%   	Nun singet und seid froh    %
		%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

		% This LilyPond-file is part of the edition of christmas music for choir a capella in the public domain *nun singet und seid froh*.
		% The work-in-progress-edition ist published at www.nun-singet-und-seid-froh.info
		% The development of music sheets for the edition is located at https://github.com/nun-singet-und-seid-froh/
		% The music represented in this file as well as the file itself is in the public domain. We strongly seeked to ensure that we do not publish music which is not in the public domain accidentally. If you anyhow find that the publication of this file hurts your copyright or other rights concerning intellectual property or any other rights of you, please contact us at info@nun-singet-und-seid-froh.info

Darauf folgt eine Leerzeile. Darauf folgt eine Zeile, in der 

## Benennung der Stimmen
Die Informationen werden in verschiedenen Variablen in *voices.aly* und *lyrix.aly* abgelegt. Die Benennung der Variablen erfolgt dabei nach folgendem Schema:

1. Jede Stimmgruppe erhält eine dreibuchstabige Abkürzung:
	+ Sopran: *sop*
	+ Alt: *alt*
	+ Tenor: *ten*
	+ Bass: *bas*
	
2. Falls eine Stimmgruppe auf mehrere Stimmen aufgeteilt wird, werden die einzelnen Stimmen mit kleinen römischen Zahlen durchnummeriert, also etwa *sopi* für Sopran 1, *sopii* für Sopran 2, usw.


 
## meta.aly

Die Datei `meta.aly` hat in jedem Template unverändert folgenden Inhalt:

## Makefile

Das `Makefile` ist ein symbolischer Link auf das allgemeine Makefile. Ein spezifisches Makefile soll nur in besonders komplizierten Fällen verwendet werden.

## wikify.py

Die `wikify.py` wird nicht verändert.
