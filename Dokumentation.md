# Infinity Mirror — Projektdokumentation

Modul „Design von Leiterplatten", HWR Berlin

---

## Was wir gebaut haben

Einen Infinity Mirror: ein Rahmen, in dem sich zwischen zwei Spiegeln ein
Lichttunnel bildet, der optisch weit nach hinten zu reichen scheint. Vorne
sitzt eine halbdurchlässige Scheibe, hinten ein normaler Spiegel, und zwischen
beiden läuft ein adressierbarer LED-Streifen umlaufend herum. Das Licht wird
zwischen den Spiegeln immer wieder hin und her geworfen; jede Spiegelung
kommt etwas schwächer durch die Vorderseite heraus, und daraus entsteht der
Eindruck eines Tunnels.

Gesteuert wird das Ganze über ein ESP32-Modul, das sich ins WLAN einwählt. Die
Muster stellt man im Browser am Handy ein, über die fertige Firmware WLED.

Unser eigentlicher Entwurfsanteil ist die **Controllerplatine**: Sie nimmt die
Spannung vom Steckernetzteil auf, schützt die Schaltung, versorgt den ESP32 und
hebt dessen Datensignal auf den Pegel, den die LEDs brauchen. Rahmen, Spiegel
und LED-Streifen sind drumherum gebaut beziehungsweise zugekauft.

---

## Wie wir auf die Maße gekommen sind

Die Größe hat sich nicht aus dem Wunschbild ergeben, sondern aus dem Drucker.

Wir wollten den Rahmen selbst drucken, statt ihn aus Holz oder Aluprofil
zusammenzubauen — das spart Werkzeug, Zukaufteile und Passungsprobleme. Ein
Rahmen dieser Größe passt aber in keinen Drucker am Stück, also musste er in
Teile zerlegt werden. Vier Ecksegmente sind die naheliegende Aufteilung: Jedes
ist gleich, man druckt viermal dasselbe, und die Klebestellen liegen jeweils in
der Mitte einer Seite statt in der Ecke, wo die Belastung größer wäre.

Damit stand die Rechnung andersherum: Die längste Kante, die auf unser Druckbett
passt, liegt bei knapp 256 mm. Ein Segment mit 255 mm Kantenlänge nutzt das fast
vollständig aus. Vier davon ergeben einen Rahmen mit **510 mm Kantenlänge**.

Das Ergebnis war zugleich eine brauchbare Größe für den Effekt — groß genug,
dass der Tunnel wirkt, klein genug, dass man ihn noch an die Wand hängen kann.
Die Innenkante bestimmt dann die Länge des LED-Streifens, und daraus ergibt sich
die Zahl der LEDs.

---

## Die Schaltung

Die Platine macht vier Dinge.

**Sie nimmt die Spannung auf.** Über eine Hohlbuchse vom Steckernetzteil, und
zusätzlich über eine Schraubklemme daneben. Die Klemme ist nicht nur Komfort:
Hohlbuchsen sind für diese Ströme grenzwertig, und mit der Klemme kann man bei
Bedarf mit dickerem Querschnitt direkt einspeisen.

**Sie schützt.** Eine rückstellende Sicherung begrenzt den Strom, falls am
Streifen etwas kurzschließt — rückstellend deshalb, weil man beim Aufbauen
durchaus mal zwei Drähte zusammenbringt und dann nicht jedes Mal eine Sicherung
wechseln will. Dahinter sitzt ein Verpolschutz aus einem MOSFET. Man könnte das
auch mit einer Diode machen, aber die würde bei unseren Strömen spürbar Wärme
produzieren. Der Transistor macht dasselbe mit einem Bruchteil der Verluste.

**Sie puffert.** Das ist der Punkt, der beim Entwurf am meisten Nachdenken
gekostet hat. Ein adressierbarer LED-Streifen zieht seinen Strom nicht
gleichmäßig: Alle LEDs übernehmen ihre neuen Farbwerte im selben Moment, am Ende
jedes Datenpakets. Der Strom springt dadurch schlagartig von fast nichts auf
seinen vollen Wert. Das Netzteil kann so schnell nicht nachregeln — es braucht
einen Augenblick, bis seine Regelung reagiert. In dieser Lücke muss die Spannung
aus den Kondensatoren auf der Platine kommen, sonst bricht sie ein.

Dabei zählt nicht nur, wie viel Ladung ein Kondensator speichert, sondern auch,
wie schnell er sie abgeben kann. Normale Elkos haben einen vergleichsweise hohen
Innenwiderstand und sind im ersten Moment träge. Wir haben deshalb
Polymer-Elkos eingesetzt, die denselben Kapazitätswert mit deutlich kleinerem
Innenwiderstand liefern. Der Spannungseinbruch beim Lastsprung fällt damit
spürbar geringer aus.

**Sie wandelt den Datenpegel.** Der ESP32 gibt sein Signal mit 3,3 V aus, die
LEDs erwarten aber ein höheres Niveau, um ein Signal sicher als „high" zu
erkennen. In der Praxis funktioniert das oft trotzdem — aber eben nicht
zuverlässig, und wir wollten uns nicht darauf verlassen. Ein kleiner
Pegelwandler-Baustein dazwischen löst das sauber.

---

## Der Entwurf mit KI

Hier liegt der eigentlich besondere Teil des Projekts: Den gesamten Schaltplan
und das Layout haben wir zusammen mit einer KI gebaut, die EasyEDA direkt
bedient hat.

### Erster Versuch: Bildschirmsteuerung

Zuerst haben wir es so probiert, wie man es naheliegenderweise tut — die KI
schaut auf den Bildschirm und klickt sich durch die Oberfläche. Screenshot
machen, Knopf suchen, draufklicken, nächster Screenshot.

Das funktioniert grundsätzlich, ist aber für ein Projekt dieser Größe
unbrauchbar. Jeder einzelne Arbeitsschritt kostet mindestens ein Bild, oft
mehrere, und ein Layout besteht aus hunderten solcher Schritte. Das Nutzungslimit
war erschöpft, lange bevor irgendetwas Sinnvolles auf der Platine stand. Dazu
kommt, dass man auf einem Bild nicht erkennen kann, ob ein Bauteil wirklich
dort liegt, wo es liegen soll — man sieht Pixel, keine Koordinaten.

### Zweiter Versuch: ein eigenes Plugin

Also haben wir den anderen Weg gewählt und uns selbst ein Plugin für EasyEDA
gebaut, über das die KI das Programm direkt anspricht — ohne Bildschirm,
ohne Klicken. Statt ein Bauteil anzuklicken und zu verschieben, wird es mit
seinen Koordinaten gesetzt und anschließend ausgelesen, um zu prüfen, ob es
angekommen ist.

Der Unterschied ist drastisch. Was vorher dutzende Bilder gekostet hat, ist
jetzt ein Befehl. Und wichtiger noch: Es ist **prüfbar**. Die KI kann nach jedem
Schritt nachmessen, statt sich auf ein Bild zu verlassen.

Wie dieses Plugin gebaut wurde, steht in der zweiten Datei:
[Bridge-Bau.md](Bridge-Bau.md).

### Was die KI gut konnte

Rechnen und prüfen. Die Auslegung der Leiterbahnbreiten nach Norm, das
systematische Durchgehen aller Verbindungen, die Kontrolle, ob irgendwo zwei
Lötflächen zu dicht beieinander liegen — das hat sie zuverlässig und
vollständig gemacht. Von Hand wäre das mühsam und fehleranfällig gewesen.

Sie hat dabei auch zwei echte Fehler in unserer ursprünglichen Vorgabe
gefunden: Der Verpolschutz war falsch herum gedacht und hätte so nicht
funktioniert, und ein Widerstand war an der falschen Stelle eingeplant, wodurch
der Transistor nie durchgeschaltet hätte. Beides hätte dazu geführt, dass die
Platine nach dem Löten einfach tot gewesen wäre — und beides hätte man ohne
Messgerät nur schwer gefunden.

### Was sie nicht konnte

Die Bauteile sinnvoll anordnen.

Das Layout, das herauskam, war **elektrisch** korrekt. Die automatische
Regelprüfung von EasyEDA meldete keinen einzigen Fehler: Alle Verbindungen da,
alle Abstände eingehalten, nichts überlappt. Nach allen formalen Kriterien war
es fertig.

Praktisch war es trotzdem nicht brauchbar. Die Bauteile lagen verstreut, ohne
erkennbare Ordnung. Dinge, die funktional zusammengehören, saßen an
entgegengesetzten Enden der Platine. Die Stützkondensatoren für die
Mikrocontroller-Versorgung standen am falschen Ende, weit weg von der Stelle,
an der sie wirken sollen. Steckverbinder lagen so, dass man beim Verdrahten
schlecht herangekommen wäre.

Nichts davon ist ein Regelverstoß. Eine Regelprüfung kennt keine Kategorie
„unaufgeräumt". Sie prüft Abstände, nicht Absichten.

### Die Überarbeitung

Wir haben uns das Layout deshalb noch einmal in Ruhe angesehen und die
Platzierung von Hand neu gemacht, bevor etwas bestellt wurde.

Dabei ist mehr passiert als ein bisschen Schieben. Durch die geordnete
Anordnung ließen sich sämtliche Leiterbahnen auf die Oberseite legen. Die
Unterseite ist dadurch eine durchgehende, ungestörte Massefläche geworden —
vorher war sie an mehreren Stellen von Leitungen durchbrochen, die auf die
andere Lage wechseln mussten. Das ist nicht nur hübscher, sondern elektrisch
besser: Der Rückstrom findet den kürzesten Weg, und die Fläche, die der
Stromkreis aufspannt, wird kleiner. Als Nebeneffekt entfiel rund ein Drittel
der Durchkontaktierungen, weil die Lagenwechsel nicht mehr gebraucht wurden.

Die Stützkondensatoren sind an die Stelle gewandert, an der sie hingehören.
Und die Versorgungsschiene für den Mikrocontroller läuft jetzt als Fläche statt
als dünne Leitung.

---

## Fertigung der Platine

Bestellt wurde bei JLCPCB, fertig bestückt. Das heißt: Wir haben die
Fertigungsdaten hochgeladen, der Hersteller stellt die Platine her und lötet
die Bauteile gleich mit auf. Die Alternative wäre gewesen, die Platinen leer zu
bestellen und selbst zu löten — bei den kleinen Bauformen auf dieser Platine
wäre das mit Hausmitteln mühsam und fehleranfällig geworden.

Das ESP32-Modul ist bewusst nicht mitbestückt, sondern wird gesteckt. So kann
man es tauschen, ohne an der Platine zu löten, und man kommt an seinen
USB-Anschluss heran, um die Firmware aufzuspielen.

---

## Der Rahmen

Konstruiert haben wir den Rahmen in Fusion, gedruckt auf einem normalen
FDM-Drucker in PLA.

### Die Grundidee

Der Rahmen ist so entworfen, dass er die Spiegel selbst hält. In den
Innenseiten laufen zwei Nuten um — eine für den hinteren Spiegel, eine für die
vordere Scheibe. Die Scheiben werden beim Zusammenbau einfach hineingeschoben.
Es braucht dadurch keine Halteklammern, keine Leisten, keine Schrauben für die
Optik, und die Konstruktion wird durch die eingeschobenen Scheiben zusätzlich
versteift.

An einer Seite ist eine kleine Aussparung in der Innenwand. Durch die wird der
LED-Streifen eingefädelt, sodass er zwischen den beiden Spiegeln umlaufen kann
und sein Anschlusskabel nach hinten ins Elektronikfach geht.

### Toleranzen

Der hintere Spiegel ist 2 mm dick, die Nut dafür 2,5 mm. Der halbe Millimeter
Luft ist nötig, weil ein 3D-Druck nicht maßgenau ist und eine zu enge Nut die
Scheibe entweder nicht aufnimmt oder beim Hineinschieben verkantet.

Vorne ist es großzügiger: Die Acrylscheibe ist 6 mm dick, die Nut aber 7 mm.
Der Grund ist die Spiegelfolie, die vorne aufgeklebt wird — wir wussten im
Voraus nicht genau, wie dick sie aufträgt. Lieber einen Millimeter zu viel
Platz als eine Scheibe, die am Ende nicht hineingeht.

### Druckzeit gegen Genauigkeit

Gedruckt wurde mit 0,2 mm Schichthöhe. Normalerweise würden wir für so etwas
feiner drucken, etwa 0,12 mm, weil das sauberere Kanten gibt.

Das war hier nicht machbar: Bei dieser Teilegröße hätte ein einzelnes Segment
über 18 Stunden gebraucht, und es sind vier Segmente. Mit 0,2 mm liegt ein Teil
bei etwa acht bis neun Stunden. Das ist der Unterschied zwischen „läuft über
Nacht" und „blockiert den Drucker drei Tage". Die Genauigkeit, die wir damit
erreichen, liegt bei ungefähr 0,2 mm — genau deshalb sind die Nuten großzügig
ausgelegt.

### Verzug und die Lösung mit den Dübeln

Beim Drucken großer flacher Teile zieht sich das Material beim Abkühlen
zusammen. Bei unseren Segmenten hat sich das an den Unterseiten bemerkbar
gemacht: Die Kanten haben sich leicht nach oben gewölbt. Die Teile lagen dadurch
nicht mehr perfekt plan aneinander.

Gelöst haben wir das mit kleinen Dübeln, die wir separat gedruckt haben. In den
Stoßkanten der Segmente sitzen passende Löcher; beim Zusammenbau werden die
Dübel eingesteckt und verklebt. Sie richten die Teile beim Zusammenfügen
gegeneinander aus und ziehen den Verzug wieder gerade. Nebenbei machen sie die
Klebestellen deutlich stabiler, weil die Verbindung nicht mehr nur auf der
Klebefläche beruht, sondern auch formschlüssig ist.

Im Ergebnis hält der Rahmen gut, obwohl die Einzelteile für sich genommen nicht
perfekt waren.

### Spiegelfolie statt Spionglas

Für die Vorderseite hätten wir auch echtes halbdurchlässiges Glas nehmen
können. Das sieht besser aus, ist optisch gleichmäßiger und weniger
empfindlich. Wir haben uns bewusst dagegen entschieden: Für diese Größe war es
deutlich zu teuer, und die Lieferzeit hätte nicht in den Projektzeitraum
gepasst. Stattdessen eine Acrylscheibe mit aufgeklebter Spiegelfolie — nicht so
schön, aber für den Effekt völlig ausreichend.

---

## Zusammenbau

Die Reihenfolge war: erst die vier Segmente paarweise zu zwei Hälften
verkleben, dann die Spiegel in die Nuten einschieben, dann die Technik
einbauen, und zum Schluss die beiden Hälften zusammenfügen.

Dass die Elektronik vor dem endgültigen Verkleben eingebaut und in Betrieb
genommen werden muss, ist wichtig: Danach kommt man nicht mehr heran. Das ist
eine bewusste Entscheidung — ein zugängliches Fach hätte eine Klappe oder
Schrauben gebraucht und den Rahmen komplizierter gemacht —, aber man muss sie
beim Zusammenbau eben mitdenken.

---

## Was beim Zusammenbau schiefging

Das war der Teil, der am meisten Zeit gekostet hat, und keines der Probleme kam
aus dem Platinenentwurf.

### Die WLAN-Verbindung

Das größte Ärgernis. Der ESP32 soll nach dem Aufspielen der Firmware ein
eigenes kleines Netz öffnen, in das man sich einwählt, um ihm die Zugangsdaten
zum Heimnetz zu geben. Genau das hat lange nicht funktioniert — das Netz kam
nicht sauber zustande, die Verbindung brach ab, die Konfigurationsseite war
nicht erreichbar. Und ohne die kommt man an die LED-Einstellungen nicht heran.

Die Ursache lag am Ende gar nicht am Modul, sondern am Heimnetz: Dort läuft
neben dem normalen WLAN noch eine Powerline-Strecke, die nicht sauber ins Mesh
eingebunden war. Das Zusammenspiel der beiden hat die Verbindung immer wieder
zerschossen. Nachdem das geklärt war, lief es.

**Die Lehre daraus:** Wir haben lange am ESP32 gesucht, obwohl der gar nicht
schuld war. Bei Verbindungsproblemen lohnt es sich, früh zu prüfen, ob die
Umgebung in Ordnung ist, statt sofort das neue Bauteil zu verdächtigen.

### Wackelkontakte am LED-Streifen

Die Anschlusskabel am gekauften LED-Streifen sind sehr dünn. In den
Schraubklemmen auf unserer Platine haben sie nicht zuverlässig gegriffen —
die Klemme drückt die feinen Litzen eher zur Seite, als sie festzuhalten.

Das Ergebnis war ein Fehlerbild, das sich wie ein Softwareproblem anfühlt: Es
leuchtet nicht, dann doch kurz, dann wieder nicht, beim Anfassen ändert sich
etwas. Wir haben eine Weile an der falschen Stelle gesucht, bevor klar war,
dass es schlicht keine durchgehende elektrische Verbindung gab.

### Das verpolte Netzteil — und der unfreiwillige Test

Unser Netzteil kam mit einem konfektionierbaren Stecker, und der war zunächst
falsch herum zusammengebaut: Plus und Minus vertauscht.

Die Folge war, dass nichts passierte. Keine Funktion, aber auch kein Schaden —
und genau das ist der Punkt. Der Verpolschutz auf unserer Platine hat
funktioniert, wie er sollte: Er hat den Stromfluss gesperrt, statt die
Schaltung durchbrennen zu lassen. Nichts ist kaputtgegangen, nichts musste
getauscht werden.

Damit war der Schutz unfreiwillig unter realen Bedingungen getestet. Ein
schönerer Funktionsnachweis als jede Messung — auch wenn wir ihn nicht geplant
hatten.

Nachdem der Stecker richtig herum zusammengesetzt war, lief die Versorgung
normal, und mit den nachgebesserten Kontakten am LED-Streifen hat der Rahmen
dann endlich geleuchtet.

---

## Was wir mitnehmen

**Eine Leiterplatte lässt sich heute mit KI entwerfen.** Das hat vor ein paar
Jahren noch anders ausgesehen. Das Rechnen, das Prüfen, das stupide
Durchgehen von hunderten Verbindungen — all das macht sie zuverlässig und
gründlich, und sie hat in unserer Vorgabe Fehler gefunden, die uns teuer
geworden wären.

**Aber nicht ohne Kontrolle.** Das Layout war nach allen formalen Kriterien
fertig und trotzdem nicht brauchbar. Das ist die wichtigste Erkenntnis aus dem
Projekt: Eine bestandene Regelprüfung heißt nicht, dass das Ergebnis gut ist.
Sie heißt nur, dass keine Regel verletzt wurde. Alles, was man nicht als Regel
formulieren kann — dass zusammengehörige Dinge beieinander liegen, dass man mit
dem Schraubendreher herankommt, dass ein Aufbau im Fehlerfall messbar ist —
fällt durch dieses Raster.

**Der Aufwand lag woanders, als wir dachten.** Ein erheblicher Teil der Zeit
ging nicht in die Schaltung, sondern in das Werkzeug, mit dem wir überhaupt
arbeiten konnten, und später in den Zusammenbau. Die eigentliche Elektronik war
vergleichsweise schnell fertig. Was Zeit gekostet hat, war ein falsch
konfiguriertes Heimnetz, zu dünne Kabel und ein verkehrt herum
zusammengesteckter Stecker.

**Und wir hätten früher anfangen sollen.** Von der verfügbaren Zeit haben wir
einen Bruchteil genutzt. Das hat am Ergebnis nichts geändert, aber jeder der
Zusammenbau-Fehler hat sich dadurch deutlich unangenehmer angefühlt, als er
musste.

---

## Ausblick: Könnte eine KI auch das Layout lernen?

Bleibt die Frage, ob die schwache Stelle — die Platzierung — eine
grundsätzliche Grenze ist oder nur fehlende Erfahrung.

Vieles spricht für das Zweite. Was gefehlt hat, war kein Fachwissen. Die
Normen, die Formeln, die Prüfregeln kannte die KI besser als wir. Gefehlt hat
die Rückmeldung aus gebauten Platinen: dass man an eine Klemme herankommen
muss, dass Messpunkte zugänglich sein sollten, dass zusammengehörige Bauteile
beieinander gehören. Diese Regeln stehen nirgends geschrieben. Man hat sie,
weil man schon einmal mit dem Schraubendreher nicht hingekommen ist.

Genau solche Rückmeldung lässt sich aber geben. Jede Überarbeitung wie unsere
ist im Grunde ein Lehrbeispiel: So war es platziert, so sieht es nach der
Korrektur aus, und das war der Grund. Sammelt man das über mehrere Projekte,
entsteht nach und nach ein Satz von Platzierungsregeln, der über das hinausgeht,
was eine Regelprüfung kennt.

Unsere Erwartung wäre, dass ein so angelernter Agent spätestens beim dritten
Projekt ein Layout abliefert, das keine grobe Nacharbeit mehr braucht. Nicht,
weil er plötzlich Intuition hätte, sondern weil das, was wir Intuition nennen,
hier zu einem guten Teil aus verdichteter Erfahrung besteht — und Erfahrung
kann man aufschreiben und weitergeben.

Dieses Projekt hat dafür schon im Kleinen funktioniert. Beim Bau des Plugins
hat uns ein bestimmtes Datenformat rund zwanzig Fehlversuche gekostet, bis wir
es herausgefunden hatten. Aufgeschrieben ist es jetzt eine Zeile. Beim nächsten
Mal kostet es nichts mehr.

Offen bleibt, ob sich Platzierungsgüte überhaupt so eindeutig beschreiben lässt.
Ein falsches Datenformat ist nachweisbar falsch. „Unaufgeräumt" ist ein Urteil
und kein Messwert. Es kann also gut sein, dass ein Agent hier nur so gut wird
wie die Begründungen, die man ihm mitgibt — und dass am Ende trotzdem jemand
draufschauen muss, bevor bestellt wird.
