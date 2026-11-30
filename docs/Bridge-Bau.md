# Wie wir die Bridge gebaut haben

Das Werkzeug, mit dem die KI EasyEDA direkt bedient — warum es nötig war, wie
wir es gebaut haben und was dabei schiefging.



---

## Erster Weg: über den Bildschirm

Der naheliegende Ansatz. Die KI bekommt ein Bild des Bildschirms, sucht darauf
den richtigen Knopf, klickt hin, bekommt das nächste Bild. Im Grunde das, was
ein Mensch auch macht.

Das funktioniert — und ist trotzdem unbrauchbar, aus zwei Gründen.

**Es ist zu teuer.** Jeder Arbeitsschritt kostet mindestens einen Screenshot,
oft mehrere, weil man nach dem Klick nachsehen muss, ob er gewirkt hat. Bilder
sind in der Verarbeitung aufwendig. Das Nutzungslimit war erschöpft, lange
bevor auf der Platine etwas Sinnvolles stand. Hochgerechnet auf ein ganzes
Layout wäre das nie durchzuhalten gewesen.

**Es ist nicht nachprüfbar.** Auf einem Bild sieht man, dass ein Bauteil
ungefähr an einer Stelle liegt. Man sieht nicht, ob es auf 0,1 mm genau dort
liegt, wo es hingehört. Gerade beim Layout ist aber genau das die Frage. Wir
hätten jede Kontrolle wieder von Hand machen müssen.

---

## Zweiter Weg: ein eigenes Plugin

EasyEDA lässt sich durch Erweiterungen ergänzen. Es gibt dafür eine
Programmierschnittstelle, über die sich praktisch alles ansprechen lässt, was
das Programm auch über seine Menüs kann — Bauteile anlegen, verschieben,
auslesen, Leiterbahnen ziehen, Prüfungen starten.

Genau das wollten wir: kein Klicken, sondern Befehle. Statt „suche das Bauteil
auf dem Bild und zieh es nach links" heißt es dann „setze R1 auf diese
Koordinate" — und direkt danach „lies mir vor, wo R1 jetzt liegt". Das ist
nicht nur schneller, es ist vor allem überprüfbar.

### Erst lesen, dann bauen

Bevor wir eine Zeile geschrieben haben, haben wir nachgesehen, wie so eine
Erweiterung überhaupt aussehen muss. EasyEDA stellt dafür ein offizielles
Entwicklungspaket bereit, dessen Quelltext öffentlich einsehbar ist.

Das hat sich sofort ausgezahlt. Aus dem Quelltext ging hervor, wie die fertige
Erweiterung verpackt sein muss und in welcher Form der Programmcode darin
vorliegen soll — Details, die man nicht erraten kann. Hätten wir geraten, wäre
jeder Fehlversuch kommentarlos gescheitert: EasyEDA sagt bei einem kaputten
Paket nicht, was daran kaputt ist. Es passiert einfach nichts.

Nebenbei kam dabei heraus, dass wir das Paket komplett selbst bauen können,
ohne das offizielle Entwicklungspaket zu installieren.

---

## Die Umwege

Bis die Verbindung stand, haben wir drei Anläufe gebraucht. Zwei davon
funktionierten und wurden trotzdem verworfen.

**Anlauf eins** lief über ein kleines Hilfsprogramm, das im Hintergrund läuft
und zwischen der KI und EasyEDA vermittelt. Technisch einwandfrei, komplett
durchgetestet. Verworfen, weil dafür dauerhaft ein Konsolenfenster offen bleiben
musste — das wollten wir nicht.

**Anlauf zwei** lief über den Browser mit einer zusätzlichen Erweiterung. Ging
auch, hing aber an einer weiteren Installation und an einem Hintergrunddienst,
der nach einiger Zeit einschläft und die Verbindung mitnimmt.

**Anlauf drei** ist der, den wir nutzen. EasyEDA gibt es auch als Programm zum
Installieren, und dieses Programm basiert intern auf derselben Technik wie ein
Browser. Startet man es mit einem bestimmten Zusatz, kann man von außen
hineinsprechen. Kein Hintergrundprogramm, keine zusätzliche Installation,
nichts, was einschläft. Der einzige Preis: EasyEDA muss über eine angepasste
Verknüpfung gestartet werden.

**Was wir daraus gelernt haben:** Die Anforderung „keine Installation" war
anfangs nicht klar formuliert, und wir haben nicht nachgefragt. Gemeint war
eigentlich „kein dauerhaft laufendes Fenster". Zwei fertige Lösungen sind
deswegen in den Papierkorb gewandert. Eine einzige Rückfrage vorher hätte
beide gespart.

---

## Die Überraschungen

### Das Hauptobjekt heißt anders, als in der Anleitung steht

Die offizielle Dokumentation beschreibt durchgehend ein bestimmtes Objekt, über
das alle Befehle laufen. Nur: Von außen betrachtet gibt es dieses Objekt gar
nicht. Die Dokumentation beschreibt die Sicht von innerhalb einer Erweiterung,
nicht die von außen.

Wir haben zuerst einen internen Zugang gefunden, der funktionierte, aber nicht
dokumentiert war — so etwas kann bei jedem Update verschwinden. Deshalb haben
wir am Ende doch eine eigene kleine Erweiterung gebaut, deren einzige Aufgabe
es ist, den offiziellen Zugang nach außen durchzureichen. Jetzt läuft alles
über den vorgesehenen Weg, und der undokumentierte dient nur noch als
Sicherheitsnetz.

### Die Erweiterung läuft in einer abgeschotteten Umgebung

Beim Bau dieser kleinen Erweiterung stellte sich heraus, dass sie in einer
stark eingeschränkten Umgebung läuft — viele Dinge, die man in einer Webseite
selbstverständlich benutzt, gibt es dort schlicht nicht. Unser erster Entwurf
hat genau darauf gebaut und ist still gescheitert: keine Fehlermeldung, es
passierte einfach nichts.

Seitdem prüfen wir solche Änderungen in zwei getrennten Durchläufen — einmal
unter den eingeschränkten Bedingungen, einmal unter normalen. Beide müssen
sauber durchlaufen, bevor etwas in EasyEDA landet.

---

## Die lehrreichste Sackgasse: die Kupferflächen

Eine Platine bekommt zum Schluss große Kupferflächen, die zum Beispiel die
gesamte Masseverbindung übernehmen. Die wollten wir natürlich auch über die
Schnittstelle anlegen.

Der Befehl dafür existiert. Er hat ihn nur jedes Mal abgelehnt — mit immer
derselben, nichtssagenden Meldung, dass die übergebenen Werte vielleicht nicht
stimmen. Wir haben rund zwanzig Varianten durchprobiert: andere Reihenfolge,
andere Formate, mehr Angaben, weniger Angaben. Alle abgelehnt. Wir waren kurz
davor, es als „geht über die Schnittstelle nicht" abzuhaken.

Die Lösung kam von der anderen Seite. Statt weiter zu raten, haben wir **eine
einzige Fläche von Hand im Programm angelegt** — ganz normal, mit der Maus, so
wie es vorgesehen ist. Und dann haben wir diese Fläche über die Schnittstelle
wieder **ausgelesen**.

Damit war der Fehler sofort sichtbar: Die Form wird intern ganz anders
beschrieben, als man vermuten würde. Mit dem echten Format hat der Befehl auf
Anhieb funktioniert — und danach konnten wir alle Flächen über die
Schnittstelle erzeugen.

**Das ist die wichtigste Erfahrung aus dem ganzen Werkzeugbau:** Zwanzig
Rateversuche an einer verschlossenen Tür haben nichts gebracht. Die Aufgabe
einmal auf dem vorgesehenen Weg zu erledigen und das Ergebnis anzusehen, hat
sie in Minuten gelöst. Bei einer Schnittstelle, die nicht sauber dokumentiert
ist, ist ein einziges echtes Beispiel mehr wert als beliebig viele Versuche.

---

## Ein Werkzeug, das wir doch gebraucht haben

Ganz ohne Bildschirm ging es am Ende nicht — allerdings andersherum als
gedacht.

Wir wollten zwischendurch nachsehen, ob das Layout wirklich so aussieht, wie
die Zahlen vermuten lassen. Die dafür vorgesehene Funktion der Schnittstelle
liefert aber kein Bild, und die Zeichenfläche direkt abzugreifen ergab nur ein
leeres Bild, weil die Grafik nach dem Zeichnen schon wieder verworfen ist.

Gelöst haben wir es über dieselbe Verbindung, über die auch die Befehle laufen:
Sie kann eine Aufnahme des fertigen Fensters liefern. Damit hatten wir die
Sichtkontrolle — und konnten unter anderem überprüfen, dass die mühsam
erkämpften Kupferflächen tatsächlich gefüllt sind und nicht nur in der
Objektliste stehen.

Der Unterschied zum ersten Ansatz ist wichtig: Wir benutzen Bilder jetzt zum
**Kontrollieren**, nicht zum **Steuern**. Gesteuert wird über Befehle, und ein
Bild gibt es nur dann, wenn wirklich jemand hinsehen muss.

---

## Was wir über das Arbeiten mit KI gelernt haben

**Quellen lesen schlägt raten.** Jedes Mal, wenn wir eine Annahme über
undokumentiertes Verhalten getroffen und nicht sofort nachgeprüft haben, ist
daraus ein Fehler geworden. Jedes Mal.

**Gegen das echte Ding testen, nicht gegen eine Nachbildung.** Unsere Tests
haben die tatsächliche Erweiterungsdatei geladen und ausgeführt, statt nur die
Logik nachzubauen. Formatfehler wären sonst erst in EasyEDA aufgefallen — wo
sie sich, wie beschrieben, als „es passiert nichts" äußern.

**Nach jedem Schritt nachmessen.** Nicht darauf verlassen, dass ein Befehl
getan hat, was er sollte, nur weil er keine Fehlermeldung ausgegeben hat. Eine
Funktion, die eigentlich etwas ändern sollte, hat bei uns in Wahrheit gelöscht
— ohne jede Rückmeldung. Das haben wir erst gemerkt, als mehrere Verbindungen
im Schaltplan fehlten.

**Erst an einem Objekt, dann an allen.** Daraus folgt die wichtigste Regel: Bei
einer Änderung, die auf viele Bauteile angewendet werden soll, erst ein
einziges anfassen und das Ergebnis ansehen. Wir haben das einmal nicht gemacht
und dabei einen Teil des Schaltplans zerstört, weil mitten in einem
Arbeitsdurchlauf etwas abgelehnt wurde, nachdem der erste Teil schon
zugeschlagen hatte.

**„Geht nicht" war zweimal voreilig.** Sowohl die Kupferflächen als auch die
Sichtkontrolle standen zwischendurch als unlösbar in unseren Notizen. Beides
ging am Ende vollständig — sobald wir aufgehört haben, denselben Weg weiter zu
probieren, und einen anderen gesucht haben.

---

## Bilanz

Das Werkzeug hat einen spürbaren Teil der Projektzeit gekostet — Zeit, die
nicht in die eigentliche Schaltung geflossen ist. Ein Teil davon war
vermeidbar, nämlich die beiden verworfenen Anläufe, die auf eine unklare
Absprache zurückgehen. Der Rest war der Preis dafür, dass EasyEDA für genau
diesen Zweck nichts Fertiges anbietet.

Gelohnt hat es sich trotzdem. Ohne die direkte Verbindung wäre das Projekt in
dieser Form nicht möglich gewesen — über den Bildschirm hätten wir nicht
einmal den Schaltplan fertigbekommen. Und das Werkzeug bleibt: Für das nächste
Projekt steht es fertig da, zusammen mit einer Liste der Fallstricke, die wir
diesmal einzeln gefunden haben.
