# | Meeting Notes | 

## |  Overview | 

Every Week on **thursday** from _1000_ to _1130_ a meeting to discuss and share information about the current progress of each group is held.
There the representatives of each group are joining and represent their group. 


Below is a list of those protocols of each meeting. 


---

# | High Court | 2023-12-14 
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

---
---

# | Meeting | 2024.01.11 

## Overview 
Es handelt sich um das erste Meeting nach dem vorletzten Zusammentreffen mit den Organisator\*innen. 
Wir haben ein letztes Feedback erhalten und wollen dies in unseren Zeitplan von 4 Wochen einplanen / setzen. 

---

## Plan | 

1. Oberflächlich die Ziele anpeilen, die wir erledigen / erreichen wollen
2. Issues betrachten, die noch eingebracht werden müssen 
3. Issues erstellen, die unsere neuen Ziele einsetzen / tracken 
	1. Timeline setzen, für die Features, die wir benötigen
	2. diese wöchentlich validieren // notieren

---

### | Ziele für finalen Prototype |

**Overworld**: 
- Brücken dynamisch erstellen bzw automatisch erstellen lassen. 
- Dialog-System -> muss auf neusten Stand gebracht werden, gemäß aktueller main-Version
- Tile-Set collision 
	- also brücken-thing dazu 
- Ui - Inventar 
- _convey information from bridge-level_
- save(management) eventuell 
- indicators 
	- for finding items in the overworld (making it not too obvious)
	- icon for indicating a bridge 
	- (optional )
	- npc for showing you all the active quests 
		- should contain a specific id that will be updated instead of the overworld 
		- its dialogue contains all the information ( active quests) 
		- if this is empty than we have resolved those quests 
**Bridge**: 
- inventory --> ready for review 
	- removing animals and restoring state of inventory 
- frog as hazard --> adapting 
- overhaul the ui for bridges ( and possibly overworld)
	- inventory 
	- buttons 
	- pause menu 
	- goal menu 
	- 
- pause menu 
- (optional, once highest priority is resolved) flipping animals  
- **dynamic grid size**
- **Integration** between both playable aspects


>[!Tip] Information

---

We went through the **issues** for both overworld / ui / bridges and marked those done **that are outdated / not necessary anymore**
- those that won't be worked on were either **closed** 
- optional **on-ice**
- 
- 

---

### Sound Effects |
- start screen music ( subtle / ambient)
	- at first only one _also for different levels_ used! 
- _if we have further time we could add separate tracks_ to each scene

**overworld**
- sound whenever one speaks with an animal (specific to its type basically)
- walking
- quest activated 
- quest solved

**bridges**:
- whenver picking up an animal, play the sound of it once 
- jump sound 
- walking
- sound upon dying 
- victory music
- _haptic sound_ for taking item from inventory

---
### Level Implementation

Goal: 
- first level
- third and fourth level from given concept

overworld implementation: done by **glenn**

Levels should be done in groups of 3:
- those people should **meet in person**
- at least one game-design person should be part of it (currently managed by **aylin**)

Current grouping:
- Ui / assets: **Katja, Raffael**
- sound effects: **Marcel,Adam**
- level design / implementation: **Aylin, tba** 
- overworld 

before splitting up ( within 2 weeks likely): 
implementing rest of bridges: Adam, Kirian, Aylin, Marcel
implementing rest of overworld: Simon, Evelyn 

---

## | Deadlines | 

Our **internal deadline** is the **28.01.2024** 
Presentation is on the: **06.02.2024**

Week until: 14.01.2024
- paul should review his pr 
- updated issues for both bridges and overworld should be shared / given 
	- 
- glenn review change in overworld
- glenn updating y-sort in overworld implementation

At the end of **21.01.2024**: 
- all **issues should be done** 
	- both for overworld and bridges
- groups for further development should be established
- **playtesting** of our current version should be done 

**after** playtests have been done and evaluated: 
- gather feedback and add this to our implementation 
- we have ~ 1 **week for that** 
- furthermore: **music / sound** should be added and ( mostly ready)


on the **28.01.2024** and on-going we should start establishing our **presentation**, meaning

---

# | High court | 2024-01-18

---

## Overview 

Wir müssen folgende Dinge organisieren: 
- Playtest 
- Feedback der Playtests
- Organisation der Präsentation

---

### Exportieren des Spiels |

should be relatively easy and can then be shipped to the people testing it. 
Furthermore It should be tested shortly before sunday ( deadline for submitting / sharing to the play testing people ).

This could be shared as "release" on github for ease of access for people.

Playtesting should be done the following: 
- at least one person ought to be talked to 


### | Playtesting | 

Progress until now:
>[!Tip] Progress of implementation can be seen on branch "final_overworld_and_bridge" -> [link to branch](https://github.com/mango-gremlin/arch-enemies/tree/feature/final_overworld_and_bridge)

- Level are done mostly ( the bridge-level to play)
	- was done quick / easy
	- minor playtesting done already, for balancing reasons
- over-world almost redrawn by now 
	- the rest will be linked 

## | Implementation | 

**to be done**:

**Bridges**:
- could've done better -> automatically tiling the background ( for the bridge level) \< was automatically pasted in final version now, see **final_overworld_and_bridge** \>
- menu / Ui will be implemented and incorporated later
- short "tutorial" slides that are presented and show the usage / capabilities of an **animal** mostly visually! 
- maybe refactoring / reimplementing the bridge scene according to "paul / adam"s refactoring program 

>[!Important] Refactoring 
>Refactoring, if done, should not require us to change / redo some implementation. 
>So it should, well, be the literal definition of refactoring "changing the implementation without changing the observable behavior in **any given context**"
>
>

As discussed before, we settled that the second branch of the reimplementation will likely not be implemented / merged to our main-branch anymore. 

We could _in the presentation_ mention this new implementation that is in development and fixes several issues / problem.
--> one could consider it for the future development of the game itself ( if considered to present it for a publisher so to say).

**Overworld**: 
- most things were added and are functional
- it remains **optional** for the overworld to obtain a _save management_ --> future project.
- ui elements / assets ought to be added too

---

