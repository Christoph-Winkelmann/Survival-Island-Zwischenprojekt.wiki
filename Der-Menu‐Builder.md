### Die Klasse "Menu"

Eines der Herzstücke dieses Programmes.

<img width="713" alt="class and constructor" src="https://github.com/user-attachments/assets/7a6ee3ec-eff5-4912-b6a8-10b1eee2b40e">

Im Constructor muss der Header, ein Artwork, eine Prompt(Überschrift/Kontext) und eine string-Liste mit Optionen angegeben werden. Außerdem zu bemerken ist das Feld "_selectedInde", welches später eine wichtige Rolle spielen wird.


***

### DisplayMenuOptions() 

Diese Methode erkläre ich zuerst. Sie ist aber Teil des Loops der Methode GetMenuChoice().
Sie ist für die visuelle Rückmeldung an den User verantwortlich.

<img width="1265" alt="DisplayMenuOptions" src="https://github.com/user-attachments/assets/74dfd375-c6f7-4efc-a45f-45c3acfbb518">

Hier werden zunächst Header, Artwork und Prompt angezeigt. Danach wird durch die Liste "_menuOptions" iteriert und jedes Element wird untereinander angezeigt. Sollte bei den Iterationen der Listen-Index mit dem Wert von"_selectedIndex" übereinstimmen, wird das entsprechende Listenelement mit dem Prefix "<<" und dem Suffix ">>" eingerahmt. Dies ist natürlich beim ersten Aufruf des entsprechenden Menüs immer das erste Listenelement.

Beispiel: 

<< Option1 >>

Option2

***

### GetMenuChoice()
Diese Methode ist dafür verantwortlich, den "_selectedIndex" basierend auf der Tastatureingabe des Users anzupassen.

<img width="1421" alt="GetMenuChoices" src="https://github.com/user-attachments/assets/a2b21bb9-27e6-40a7-929f-de7593c68337">

Wie man sieht, wird das Menü in jedem Schleifendurchlauf komplett neu gerendert. Dies erzeugt eine Art "Flackern" der Konsole. Mir ist bewusst, dass man das mit dem gezielten Löschen einzelner Zeilen der Konsole umgehen kann. Zunächst war mir die Funktionalität jedoch wichtiger, als diese visuelle Feinheit. Möglicherweise wird dies aber später noch optimiert.

Zurück zur Funktionsweise der Mothode:

In einer Fallentscheidung erkennt die Methode, welche Taste der User gedrückt hat. "Pfeiltaste nach oben" dekrementiert den "_selectedIndex", "Pfeiltaste nach unten" inkrementiert "_selectedIndex" und die "Enter" Taste beendet die Methode und legt somit den finalen Wert von "_selectedIndex" fest.


***

### Beispiel-Menü

Anmerkung:

"TitleScreen" ist eine eigene Klasse, die von der Parent-Klasse "Scene" erbt. Wichtig ist hier das "Menu-Objekt".

<img width="1099" alt="MenuBuilderInAction - TitleScreen" src="https://github.com/user-attachments/assets/5f070a06-6ad1-4d60-b7f7-44cfc49fb4c8">

Im Title-Screen gibt es noch keinen Header. Der wird erst im Spiel wichtig. Als Artwork und Promt sind hier jeweils ASCII-strings eingebettet und die Collection mit Menü-Optionen ist auch gut zu erkennen.

In anderen Screens wird man anstelle von hart-gecodeten Optionen auch modulare Schreibweisen sehen (z.B. Crafting.notCrafted).

Der "_selectedIndex aus der Methode GetMenuChoice() wird hier ausgegeben und in einem Switch verwendet. In diesem Switch können dann gezielt andere Orte des Programmes angesteuert werden.