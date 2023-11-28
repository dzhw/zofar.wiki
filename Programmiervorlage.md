# index
#### tc
(alle)

#### vn
cict01

#### qt
Mehrfachauswahl

#### hl

#### in

#### q
**Herzlich willkommen zur Befragung!** **For an English version of the survey please click the flag in the header!** In Abhängigkeit von Ihrer persönlichen Lebenssituation wird <ins>die Befragung zwischen 20 und 30 Minuten dauern</ins>. Sie können die Befragung auch am Smartphone ausfüllen, allerdings ist die Beantwortung an einem größeren Bildschirm bequemer und schneller. Sie haben jederzeit die Möglichkeit, die Befragung zu unterbrechen und zu einem späteren Zeitpunkt fortzuführen. Wenn Sie alle Fragen beantwortet haben, haben Sie anschließend die Gelegenheit, an der angekündigten Verlosung teilzunehmen.

**Für Ihre Teilnahme danken wir Ihnen bereits an dieser Stelle ganz herzlich!**

Dr. Test und Dr. Test 
Projektleitung Befragung

**Hinweise zum Datenschutz** 

Ihre Teilnahme ist selbstverständlich freiwillig. Ihre Angaben werden für Forschungs- und Evaluationszwecke genutzt. Sämtliche Daten werden nur in anonymisierter Form publiziert und anderen Wissenschaftler(inne)n nur anonymisiert zur Verfügung gestellt. Ihre Kontaktdaten werden stets getrennt von den Befragungsdaten verarbeitet und gespeichert. Keinesfalls werden Ihre Kontaktdaten an Dritte weitergegeben.

#### is

#### it1

#### it2

#### ao
(cict01): 1 : : Ja, ich habe die Hinweise zum Datenschutz (siehe Link weiter oben) gelesen und bin damit einverstanden. 

**Kontakt** 

Bei **Fragen zum Datenschutz** wenden Sie sich bitte an den Datenschutzbeauftragten des DZHW, Herrn Max Mustermann: Tel.: +49 123 456 789; E-Mail:
##URL:datenschutz@befragung.test##. Weitere Informationen zum Datenschutz am DZHW finden Sie ##URL:hier##. Auch bei allen **_anderen Fragen und Anmerkungen_** stehen wir Ihnen gerne zur Verfügung: Telefonisch erreichen Sie die Projektmitarbeiterin Maria Musterfrau unter+49 132 456 789. Sie ist auch per E-Mail an ##URL:befragung@befragung.test## erreichbar.

#### mv

#### ka

#### vc

#### av

#### kh

#### fv 
(flag_index): Bitte beachten Sie, dass ohne Zustimmung zu den Datenschutzbestimmungen eine Teilnahme an der Befragung leider nicht möglich ist.

#### hv

#### fo

#### tr
1. GOTO offer IF cict01 = 1 AND Display width < 400px (Mobile)
1. GOTO X01 IF cict01 = 1 AND Display width >= 400px (Mobile)
1. GOTO F01/cancel1 IF cict01 = SYSMISS

#### hi
Hinweistext (fv) bitte in rot

------------------------

# A001

#### tc
IF cpl006 != 2 OR 4

#### vn
var01

#### qt
Einfachauswahl mit vertikalen ao

#### hl

#### in 
Die Befragung ist in vier thematische Blöcke gegliedert, die durch die Buchstaben A bis D gekennzeichnet werden.

#### q 
Bei der letzten Befragung im <PRELOAD001> haben Sie noch promoviert. In der Zwischenzeit kann sich daran etwas geändert haben. Bitte geben Sie an, was aktuell auf Sie zutrifft.

#### is
Ihr Promotionsverfahren gilt als abgeschlossen, wenn Sie die **letzte** Prüfung (in der Regel: _Disputation_ oder Rigorosum) erfolgreich abgelegt haben.

#### it1

#### it2

#### ao1
1 : : Ich promoviere.

#### ao2
5 : : Ich habe meine Dissertationsschrift bzw. alle relevanten Arbeiten zur Begutachtung eingereicht.

#### ao3
2 : : Ich habe das Promotionsverfahren abgeschlossen.

#### ao4
3 : : Ich habe mein Promotionsvorhaben unterbrochen.

#### ao5
4 : : Ich habe mein Promotionsvorhaben abgebrochen.

#### mv

#### ka

#### vc

#### av

#### kh

#### fv
(flag_A01): Für den weiteren Verlauf der Befragung ist diese Frage wichtig. Ohne eine Angabe würden Sie Fragen erhalten, die nicht auf Ihre Situation zutreffen. Beantworten Sie deshalb bitte diese Frage, um fortfahren zu können.

#### hv

#### fo
Antwortoptionen (Zebramuster)

####  tr

1. GOTO A002 IF var01 = 3
1. GOTO A003 IF var01 = 1 OR var01 = 5
1. GOTO A004 IF var01 = 4
1. GOTO A005 IF var01 = 2
1. GOTO B002 IF var01 = SYSMISS

#### hi
Hinweistext (fv) bitte in rot