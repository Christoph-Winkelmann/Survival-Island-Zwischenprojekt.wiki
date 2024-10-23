### Methode TakeOneAction()

<img width="571" alt="ActionFlow" src="https://github.com/user-attachments/assets/e43c7c7a-54c5-4143-95f1-908bbabc384c">

Wie man in der [Methode Run()](https://github.com/Christoph-Winkelmann/Survival-Island-Zwischenprojekt/wiki/Location-(Klasse)#methode-run) in der Klasse [Location](https://github.com/Christoph-Winkelmann/Survival-Island-Zwischenprojekt/wiki/Location-(Klasse)) sehen kann, wird der User bei allem was er tut in diese Klasse bzw. Methode geleitet.

Sie bildet den Ablauf einer Spieler-Aktion ab, prüft dabei entsprechende Booleans und leitet in relevante Methoden weiter.

Bevor ich diese Methode geschrieben hatte, wurde der Ablauf der verschiedenen Spieler-Aktionen dezentral koordiniert. Das heißt, es war sehr chaotisch und ich bekam Probleme mit Zugriff und Schutzgrad.

Diesen Knotenpunkt hier zu haben, macht das Program und den Action-Flow nicht nur leserlich und übersichtlich, sondern seitdem funktioniert auch alles andere besser im Programm :)