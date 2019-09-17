== Wiki zu Zofar ==

Allgemeine Infos zu Zofar und dem responsiven Design.

== Breakpoints ==

* 0-575 Pixel
* 576-767 Pixel
* 768-991 Pixel
* 992-1199 Pixel
* ab 1200 Pixel

== Abwärtskompabilität ==

tba

== HTML5 Usage/Usability ==

tba

## Zofar-Programming
### Data types
| Datentyp   | Beschreibung  |
|---|---|
| number   | Erfasst numerischen Wert  |
| boolean   | Erfasst ob eine Antwort ausgewählt (True) oder nicht ausgewählt (False) wurde.  |
| string   | Zeichenkette die als text, number oder grade definiert werden kann.   |
| singleChoiceAnswerOption   | Erfasst ein value für eine gegebene Antwort.  |


### Operators
|Operator  |   |Zofar  |Beispiel in Zofar   |
|---|---|---|---|
| größer   | >   | gt, >   | zofar.asNumber(variablename) gt 1  |
| kleiner   | <   | lt, <   | zofar.asNumber(variablename) lt 1  |
| größer oder gleich   | ≥   | ge, ≥   | zofar.asNumber(variablename) ge 1  |
| kleiner oder gleich   | ≤   | le, ≤   | zofar.asNumber(variablename) le 1  |
| gleich   | ==   | eq, ==   | zofar.asNumber(variablename)==1  |
| ungleich   | !=   | ne, !=   | zofar.asNumber(variablename)!=1  |
|    |    |    |   |
| AND   | &&    | and   | zofar.asNumber(variablename)==1 AND zofar.isMissing(variablename)  |
| OR   | ‖   | or   | zofar.asNumber(variablename)==1 OR zofar.isMissing(variablename)  |
| NOT   | !   | !   | !zofar.asNumber(variablename)==1  |
|    |    |    |   |
| addieren   | +   | +   | (zofar.asNumber(variablename.value)+1.0)  |
| subtrahieren   | -   | -   | (zofar.asNumber(variablename.value)-1.0)  |
| multiplizieren   | *   | *   | (zofar.asNumber(variablename.value)*1.0)  |
| dividieren   | /   | /   | (zofar.asNumber(variablename.value)/1.0)  |


### Functions
| Funktion   | Beschreibung    | Rückgabewert  |
|---|---|---|
| zofar.asNumber(variablename)   | Konvertiert den Wert der Variable in eine Zahl   | Zahl  |
| zofar.isMissing(variablename)   | Prüft, ob eine Variable bereits initiiert wurde und einen Wert enthält    | TRUE, FALSE  |
| zofar.valueOf(variablename)   | Liest den Wert einer Variable aus   | Wer der Variable  |
| zofar.inList   | Pürft, ob eine Variable in einer vorgegebenen Liste enthalten ist   | TRUE, FALSE  |
| navigatorBean.isSame()   | Prüft, ob ein Reload der Seite durchgeführt wurde   | TRUE, FALSE  |
| zofar.sumDoubleValue   | Summiert eine vorgegebene Liste   | Summe  |

