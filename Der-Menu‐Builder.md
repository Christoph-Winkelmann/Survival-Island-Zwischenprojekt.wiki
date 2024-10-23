Eines der Herzstücke dieses Programm ist die Klasse "Menu".

Im Constructor muss der Header, ein Artwork, eine Prompt(Überschrift/Kontext) und eine string-Liste mit Optionen angegeben werden. Außerdem zu bemerken ist das Feld "_selectedInde", welches später eine wichtige Rolle spielen wird.

<img width="713" alt="class and constructor" src="https://github.com/user-attachments/assets/7a6ee3ec-eff5-4912-b6a8-10b1eee2b40e">

Die Methode DisplayMenuOptions() erkläre ich zuerst, ist aber Teil des Loops der Methode GetMenuChoice().

Hier werden zunächst Header, Artwork und Prompt angezeigt. Danach wird durch die Liste "_menuOptions" iteriert und jedes Element wird untereinander angezeigt. Sollte bei den Iterationen der Listen-Index mit dem Wert von"_selectedIndex" übereinstimmen, wird das entsprechende Listenelement mit dem Prefix "<<" und dem Suffix ">>" eingerahmt. Dies ist natürlich beim ersten Aufruf des entsprechenden Menüs immer das erste Listenelement.

<img width="1265" alt="DisplayMenuOptions" src="https://github.com/user-attachments/assets/74dfd375-c6f7-4efc-a45f-45c3acfbb518">

Durch Drücken der "Pfeiltaste oben", "Pfeiltaste unten" und "Enter"