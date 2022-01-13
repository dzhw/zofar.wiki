# JSON-Objekt
## JSON-Array

(siehe auch: [json.org](https://www.json.org/json-en.html))

Das JSON-Array ist der zentrale Speichercontainer der Episodendaten. Das Array ist dabei ein String, also eine bloße Zeichenkette, in der eine Liste von JSON-Objekten abgebildet wird. Das Array/die Liste wird von eckigen Klammern eingerahmt:

`[Objekt1, Objekt2, Objekt3, ...]`

Ein leeres Array besteht aus lediglich zwei eckigen Klammern:

`[]`

## einzelnes JSON-Objekt / Episoden-Objekt

Innerhalb des JSON-Arrays finden wir einzelne Einträge, welche wiederum bloße Zeichenketten sind. Diese Einträge werden jeweils von geschweiften Klammern eingerahmt:

`{hier ist ein einzelnes JSON-Objekt}`

Für jede erstellte Episode wird ein solches JSON-Objekt erstellt, welches im Rahmen des Episodeninstrumentes (bestehend aus dem Kalendarium und den Detailfragen) ergänzt und verändert wird.

Ein einzelnes JSON-Objekt besteht dabei aus einer beliebigen Anzahl von Eigenschaftspaaren, die jeweils dem untenstehenden Muster folgen:

`key: value`

(Je nach Konvention kann auch von `name: value` oder anderen Ausdrücken gesprochen werden.)

Zofar nutzt solche _key-value-Paare_, um jeweils eine Eigenschaft des Episoden-Objekts zu hinterlegen. Dies können klassische Befragungsvariablen sein, die innerhalb des Moduls erhoben werden:

`{'var01': 'Antriebsmechaniker*in', 'var02': 'weiß ich nicht mehr', 'var03': '2345,67'}`

Zur besseren Lesbarkeit brechen wir hier nach jedem vollständigen Paar um - hier der gleiche String wie oben, aber umgebrochen:
```
{
    'var01': 'Antriebsmechaniker*in', 
    'var02': 'weiß ich nicht mehr', 
    'var03': '2345,67'
}
```


Zudem benötigen wir systembedingt einige solche _key-value-Paare_, um die Funktionalitäten des Kalendariums zu ermöglichen, beispielsweise die folgenden: 

```
{
    'id': 0,
    'type': 'Slot2',
    'color': 'red',
    'slot': '3'
}
```

(Zur Bedeutung der einzelnen _keys_ bitte unten in die Tabelle schauen.)


Ein vollständiges Episoden-Objekt sieht daher so aus:

```
{
    'id': 0,
    'type': 'Slot2',
    'color': 'red',
    'slot': '3',
    'var01': 'Antriebsmechaniker*in', 
    'var02': 'weiß ich nicht mehr', 
    'var03': '2345,67'

}
```

Die Reihenfolge der Paare ist dabei kontingent, sie werden _nicht geordnet_ und auch _nicht in konsistenter Reihung_ angezeigt


Ein komplettes JSON-Array mit zwei Episoden sieht so aus:
```
[
    {
        'id': 0,
        'type': 'Slot2',
        'color': 'red',
        'slot': '3',
        'var01': 'Antriebsmechaniker*in', 
        'var02': 'weiß ich nicht mehr', 
        'var03': '2345,67'
    },
    {
        'id': 1,
        'type': 'Slot3',
        'color': 'blue',
        'slot': '2',
        'var01': 'Zerspanungsmechaniker*in', 
        'var02': 'ziemlich gut', 
        'var03': '4321,09'
    }
]
```

So sieht das obenstehende Array ohne ohne Einrückungen und Umbrüche aus:

`[ { 'id': 0, 'type': 'Slot2', 'color': 'red', 'slot': '3', 'var01': 'Antriebsmechaniker*in', 'var02': 'weiß ich nicht mehr', 'var03': '2345,67' }, { 'id': 1, 'type': 'Slot3', 'color': 'blue', 'slot': '2', 'var01': 'Zerspanungsmechaniker*in', 'var02': 'ziemlich gut', 'var03': '4321,09' } ]`




~Er besteht aus den einzelnen Objekten der Episoden und deren Eigenschaften, wie id,  Name, Typ, Beginn, Ende, Status sowie den zusätzlich erfragten  Episodendetails~



## JSON
type | Gibt den Typ   einer Episode wieder, die aus dem Kalendarium definiert wird
state | Gibt den   Status einer Episode an:


# Variablen

## Steuerungsvariablen - persistent
episode_index | Ist der   Identifikator einer Episode; zählt von 0 und in der Reihenfolge der   Eintragung, spiegelt keine zeitliche Ordnung der Episode wieder
Steuerungsvariable | Beschreibung
-- | --


## Hilfsvariablen - persistent
Hilfsvariable | Beschreibung
-- | --


. | new: die Episode wurde erstellt, aber noch nicht als bearbeitet   definiert,
. | done: die Episode wurde als abgeschlossen definiert
. | updated: die Episode wurde verändert
. | Der Status wird durch trigger verändert, die vom Projekt definiert werden
startDate | Timestamp   für den Start einer Episode
endDate | Timestamp   für das Ende einer Episode
totalCount | Zählvariable   für alle erstellten Episoden
episodeData | Hilfsvariable   für die Informationen, die im Kalendarium für jede Episode erhoben werden   (mindestens: type, startDate und endDate; kann ergänzt werden, z. B. mit name   u. a.)
calendarComplete | Gibt an, ob   das Kalendarium Monatslücken enthält
. | true: das Kalendarium ist vollständig (enthält keine Lücken)
. | false: das Kalendarium ist unvollständig (enthält Lücken)
v_episodeCount | Zählvariable   für die Episoden eines bestimmten Typs (hier vocational training)
v_episodeCount_done | Zählvariable   für die fertigen Episoden eines bestimmten Typs (hier vocational training)
v_startmonth | flüchtige Hilfsvariable für den Startmonat einer Episode; | werden aus dem   Timestamp des startDate und endDate der Episode gelesen und in ein human   readable Format übersetzt um für Einblendungen verwendet werden zu können;   werden ständig aktualisiert und gibt nur die Daten der aktuellen Episode an
v_startyear | flüchtige Hilfsvariable für das Startjahr einer Episode
v_endmonth | flüchtige Hilfsvariable für den Endmonat einer Episode
v_endyear | flüchtige Hilfsvariable für das Endjahr einer Episode


## Hilfsvariablen - flüchtig
Hilfsvariable | Beschreibung
--|---
. | .

# Zofar Functions for Episode Calendar

## allgemeine Zofar Functions

### zofar.asInteger

### zofar.asNumber

### zofar.assign

### zofar.baseUrl

### zofar.ifthenelse

### zofar.isMissing

### zofar.isMobile

### zofar.labelOf

### zofar.list

### zofar.log

### zofar.map

### zofar.nothing

### zofar.randomOf

### zofar.resetVars


### zofar.toInteger

### zofar.urlencode

### zofar.userAgent

### zofar.valueOf




## Zofar functions für JSON

### zofar.addOrReplaceJson

### zofar.isEpisodesComplete

### zofar.jsonArr2str


### zofar.defrac

### zofar.frac

### zofar.getFromMap

### zofar.getJsonPropert

### zofar.getJsonProperties

### zofar.getOrCreateJson

### zofar.hasEpisodes

### zofar.maxEpisodeID

### zofar.mergeEpisodes

### zofar.nextEpisodeIndex

### zofar.setJsonPropert

### zofar.setJsonProperties

### zofar.splitEpisode

### zofar.str2jsonArr




## Zofar functions für Zeitstempel

### zofar.getMonth

### zofar.getMonthFromStamp

### zofar.getTimeStamp

### zofar.getYearFromStamp

### zofar.setMonthToStamp

### zofar.setVariableValue

### zofar.setYearToStamp