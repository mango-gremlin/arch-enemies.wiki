# | Meeting Notes | 

## |  Overview | 

Every Week on **thursday** from _1000_ to _1130_ a meeting to discuss and share information about the current progress of each group is held.
There the representatives of each group are joining and represent their group. 


Below is a list of those protocols of each meeting. 


---

# || Meeting 2023 | 12 | 14 
Anwesend: 
- Marcel 
- Glenn 
- Evelyn 
- (Katja zum Ende hin) 

### Themen | 
Es wurden folgende Themenbereiche besprochen: 
- Progress der einzelnen Gruppen 
	- Overworld
	- Bridges
- Iteration von Game-Design und deren Ergebnisse
- Story Konzeption
- Probleme bei der Umsetzung, Kommunikation o.ä.

Prinzipiell wurden für die großen Gruppen (Overworld,Bridges,Game-Design,UI/Assets) Ziele besprochen für folgende Zeiträume:
- Zielsetzung bis zum 2023-12-23, also Beginn Winterferien
- Zielsetzung bis zum 2024-01-09, also nächstes Meeting mit Supervisor\*innen
## Bridges :
Es wurde zuerst über den Stand, Probleme und Ziele der **Bridges-Gruppe** gesprochen:

Es wird das Lösen von Bugs, die innerhalb eines Bridge-Games auftreten, priorisiert und quasi vor die Integration von neuen, großen Features gestellt.

Unter Anderem zählen dazu:
- Hitboxes fixen 
- herumziehen von Tieren, die platziert wurden
- Problem, dass connected Animals nicht gezogen werden können

Weiterhin gibt es einen Bug, welcher in seiner Schwierigkeit / Komplexität vorgezogen und baldig bearbeitet, vielleicht auch dediziert betrachten und erkannt werden sollte: 
-> Es wird hierzu noch ein Issue geben, welches diesen beschreibt und anschließend mit diversen Ursachen bearbeitet werden soll. 
Da er **gamebreaking** sein kann und relativ häufig auftritt, sollte er priorisiert betrachtet und bis zum **09.01.2023** gelöst werden.

--> **Hier wurde angemerkt**: 
Es wird soeben vorgezogen Bugs, wo man die Ursache kennt und die man umsetzen kann, zuerst zu fixen und anschließend dann etwa diesen spezifischen Bug zu bearbeiten, da er eventuell so _leichter erkannt_ oder _indirekt gelöst_ werden kann

>[!Warning] Shores refactoren (#64) | Code quality
>Die Implementation ist in ihrer Grundstruktur noch nicht optimal und sollte bearbeitet werden. 
>Es gibt hierfür Ansätze, aber es sollte baldig gelöst und verbessert werden. 


### | Ziele bis zum 2024.01.09 | 

**Bugs**:
- die meisten Bugs ( bis auf den obigen, je nach Schwierigkeit) sollten gefixed und gelöst sein / werden

**Features**:
- Schlange ziehen und dabei schon die Hitbox berechnen, sodass man sie gar nicht erst platzieren darf
- Hazards als Template umsetzen können, sodass das einfügen neuer relativ einfach ist
- Bereitstellung einer UI/Hotbar, wo man die Tiere herausziehen und reinziehen kann
	- gibt an, wie viele Tiere vorhanden sind
	- Tiere aus der Tilemap ziehen und somit wieder ins Inventar aufnehmen können
- reset button des levels, der das Level zurücksetzt


## | Game Design | 
Das Game-Design Team hat sich getroffen, um den großen Strukturwandel, dass Combat entfernt wurde, entsprechend einzuplanen und weiterhin Fragen von den einzelnen Gruppen (Overworld / Bridges) bearbeitet.

Änderungen zu **Items**: 
- Es gibt eine feste Menge von Items, die in der Welt gesammelt / gefunden werden können
	- können genutzt werden, um NPCs zu rekrutieren
- in Bridge-Leveln lassen sich Items als _Bonus_ erreichen, sofern man das Level unter Einsammeln dessen, schaffen kann. 
- Items sind sonst _einmalig_ in der Overworld zu finden.

>[!Important]  Bridge Implementation | Kapazitäten
>Sofern die Personen der Bridge-Gruppe nicht genug Kapazität haben, um die Aufgaben in gegebenen Zeitrahmen bearbeiten oder lösen zu können, könnten unter Umständen ein/zwei Personen der Overworld zu dem Bridge-Team wechseln, um sie in der Entwicklung zu unterstützen ( Bedenke, man, dass sie viele Bugs finden und lösen müssen)
>
>Ob diese Unterstützung notwendig ist, hängt davon ab, ob das Tema die meisten Bugs bis zum **Samstag (16.12.2023) abarbeiten** kann oder nicht.
>
>Sofern das nicht erreicht wird und somit ein Defizit in der Ausarbeitung auftritt, können dann anschließend ein / zwei Personen aus der Gruppe herüberwechseln
>
>**Adam** bietet sich dabei an, in das Team zu wechseln.
>Weiterhin hat die Bridges-Gruppe auch zugestimmt, dass sie diese Hilfe annehmen würden ( Repräsentation: Marcel, Katja )



---

## | Overworld | 

>[!Error] Evelyn sollte ihre Aufgaben stärker deligieren
>Sie zieht sich die großen Code-Bereiche zu sehr auf sich selbst, wodurch die anderen Team-Personen, weniger machen können, weil sie von ihr abhängig sind. 
>
>**Aus diesem Grund** sollte sie mehr aufteilen, sodass die Arbeit verteilt und am Ende schneller verarebeitet und gelöst werden kann. 



>[!Warning] Wichtig | Delegieren von Aufgaben
>Da es ein Kurs ist, bei welchem alle Personen teilhaben und aktiv beitragen möchten und sollten, ist es **wichtig, dass Deadlines und Aufgaben** eingehalten werden. 
>
>Sofern für Personen keine Zeit besteht, dann **sollten sie es kommunizieren**, sodass dann die Aufgaben entsprechend delegiert werden können 




>[!Definition] 
>Könnt ihr uns bis Samstag eine _aktualisierte Version_ der Beispiel-Map ( Insel ) aus dem Wiki ( 04-Overworld-Navigation) bereitstellen.
>
>Wünsche dafür: 
>- mind (?) 1x Item, 
>- 2x Insel / 
>- 1x Brücke zwischen beiden 
>- mind. 1 Dialogue 
> 
>--> Das Brückenlevel sollte lösbar sein in seiner Konzeption ( also man kann genug tiere auf der Insel erhalten, quasi ) 
>
>Es geht primär darum, dass man irgendeine Insel hat, wo man so ungefähr das Spiel und dessen Geschehen hat und so vielleicht schauen könnte, wie es sich im Gameplay anfühlt ((   )) 
>
>Denke da sind vielleicht Aspekte, wie : 
>-> wie gut kann man Items sammeln / finden ? 
>-> SInd Quests ( hole X ) satisfying oder so idk? 
>-> ist die Insel groß genug / zu klein ? 


Die Ziele aus [[125.08_meeting_overworld_20231211]] wurden nochmals kommuniziert.
und besprochen.

### | Dialoge | 

Es werden Dialoge benötigt, die unter Umständen auch eine Story vermitteln.
Wir brauchen ferner eine ungefähre Chronologie unserer Story und der möglichen Dialoge etc.


> Man könnte die Dialoge ungefähr in einem Nachmittag umsetzen und besprechen. 

**Details** finden sich in #146 und #144

Die **Implementation** dazu sollte separat passieren. ein möglicher Ansatz wurde unten schnell konzipiert
### Ansatz Dialog Implementation: 
| Klasse <->  |die einen internal State des Dialogsystemes darstellt 

Die Ausführung dazu findet sich in #145, wo Evelyn weitere Ideen formuliert hat.

## | UI | 

-> Cutscene zu Beginn des Spieles | Am Ende sollte das passieren, noch nicht jetzt. Gibt eine Einführung in das Spiel und dessen Geschehen.

Haben ihre Tasklist, die von ihnen abgearbeitet und gelöst wird.
Diese sollten / werden dann nach und nach ins Spiel übernommen.