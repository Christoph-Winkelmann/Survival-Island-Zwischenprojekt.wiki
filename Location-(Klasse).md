### Locations Constructor:

<img width="1426" alt="LocationsConstructor" src="https://github.com/user-attachments/assets/3b4bc6d9-12d7-441b-a9fd-ad2f2d3c5dc6">

Hier sieht man die Blaupause, nach der jede Location gebaut wird:

Name und Artwork werden hinterlegt und die Modifikatoren, welche die jeweilige Location ausmachen.


***


### Universelle Methode Run()

<img width="1413" alt="UniversalLocationRunMethod" src="https://github.com/user-attachments/assets/9af9463e-68f0-4136-95e0-85d29c6cf237">


Diese Methode ist vom Aufbau fast identisch mit dem [TitleScreen](https://github.com/Christoph-Winkelmann/Survival-Island-Zwischenprojekt/wiki/Menu-(Klasse)#beispiel-men%C3%BC). Es gibt ein Menu-Objekt und einen Switch.

Da die hier eingegebenen Parameter nicht hard-gecoded sind, kann jedes Child von Location diese Methode nutzen und es werden immer die korrekten Werte genutzt.


***


### Beispiel Location

<img width="1424" alt="ExampleLocation" src="https://github.com/user-attachments/assets/8b727417-0cd6-4e13-b034-05e9301d3bea">

Hier ist der "Beach" als Beispiel für eine spezielle Location. Hier werden noch ein paar virtuelle Methoden überschrieben, welche dann die speziellen Werte von "Beach" ausgeben.