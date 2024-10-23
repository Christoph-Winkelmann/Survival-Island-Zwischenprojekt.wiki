### Methode GatherResources()

<img width="1447" alt="GatherResourcesMethod" src="https://github.com/user-attachments/assets/5982ac18-e29c-4421-881e-66868b6bfbcd">

Für jeden Rohstoff, den es im Spiel gibt, müssen unterschiedliche Kombinationen von Modifikatoren herangezogen werden:

Der Ort, die Spieler-Profession-Werte, ein Zufallswert.  

Zusätzlich wirkt sich das Vorhandensein bzw. Nicht-Vorhandensein von bestimmten Werkzeugen ebenfalls auf die Berechnungen aus.

Da es sechs verschiedene Rohstoffe gibt, müssen sechs verschiedene ALgorithmen (zwölf, wenn man den Werkzeug-Fall dazu zählt) ausformuliert werden.

Ich habe lange darüber nachgedacht und verschiedene Versionen gehabt. Als diese Version hier endlich das gewünschte Ergebnis geliefert hat, war ich froh und habe es dabei belassen. Wenn es für diese Berechnung einen weniger code-intensiven ANsatz gibt, bin ich froh über Feedback!

Am Ende werden die so errechneten Mengen in zwei verschiedenen Listen gespeichert: Das permanente Inventar und das temporäre "DailyInventory". Letzteres wird am Ende des Tages wieder geleert.


***


### Methode Travel()

<img width="1145" alt="TravelMethod" src="https://github.com/user-attachments/assets/9bcb868f-c1c4-4439-8d6b-29c684ccdeec">

Diese Methode funktioniert wieder mit dem bekannten [Menü](https://github.com/Christoph-Winkelmann/Survival-Island-Zwischenprojekt/wiki/Menu-(Klasse)).

Als Optionen werden hier aus den speziellen Locations (z.B. Beach) die dort hinterlegten "Connections" angezeigt. Hierzu wird die virtuelle Methode GetConnectionsObj() bzw. deren überschriebene Version in der jeweiligen Location genutzt.

Diese Methode habe ich wahrscheinlich am häufigsten umgeschrieben. Dass sie bis zuletzt weiter verbessert wurde, sieht man daran, dass sie sehr modular gehalten ist und auch Eingabe-Parameter verlangt (damit habe ich leider erst spät begonnen).

Bis zu dieser Version ist diese Methode sehr an Code-Zeilen geschrumpft und ich bin sehr zufrieden damit.