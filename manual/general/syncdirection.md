# Sync Direction

![](<../../.gitbook/assets/2022-10-18 - SyncDirection.png>)

Wir haben kürzlich die neue Funktion **SyncDirection** hinzugefügt, daher hier ein kurzer Überblick.

#### Warum SyncDirection

Normalerweise werden Daten in OnSerialize vom Server zum Client synchronisiert.

Manche Komponenten wie NetworkTransform müssen jedoch vom Client zum Server synchronisieren können, etwa bei Bewegung mit Clientautorität.

Früher mussten wir \[Command]s verwenden, um clientautoritative NetworkTransform-Daten zum Server zu übertragen, da OnSerialize nur vom Server zum Client lief. Das hat mehrere Nachteile:

* Es ist viel zusätzlicher Code nötig, wenn sowohl OnSerialize als auch manuelle Remote-Aufrufe vorhanden sind.
* Es kostet zusätzliche Bandbreite: Jeder Command enthält einen Funktions-Hash usw.
* Intervalle müssen manuell implementiert werden, da syncInterval nur für OnSerialize gilt.

Wie du siehst, wäre es großartig, wenn es eine Option gäbe, mit der OnSerialize auch vom Client zum Server laufen kann.&#x20;

{% hint style="info" %}
Beachte, dass ClientToServer eine leichte Vereinfachung ist. Technisch läuft es vom Besitzer-Client zum Server und wird von dort an alle anderen beobachtenden Clients weitergeleitet, die nicht Besitzer sind.&#x20;

_Beim clientautoritativen NetworkTransform bedeutet das, dass deine lokale Bewegung an den Server gesendet wird, der sie dann an die anderen Spieler weitergibt, damit sie auch deine Bewegung sehen._
{% endhint %}

Kurz gesagt haben wir SyncDirection für Komponenten mit Clientautorität vollständig implementiert.

Zusammenfassung:

* **ServerToClient** ist der Standard. **OnSerialize** (und alle SyncVars und SyncLists) werden bei jedem syncInterval vom Server zum Client gesendet. **OnDeserialize** wird auf dem Client aufgerufen.
* **ClientToServer** ist für clientautoritative Komponenten gedacht. **OnSerialize** wird bei jedem **syncInterval** auf dem Besitzer-Client aufgerufen. Das Ergebnis wird dann an den Server gesendet, wo **OnDeserialize** aufgerufen wird. Anschließend leitet der Server es an alle anderen Clients außer dem Besitzer weiter. Auf diesen Clients wird dann ebenfalls **OnDeserialize** aufgerufen.

Beachte, dass ClientToServer-Daten auf dem Server in OnDeserialize weiterhin überprüft werden können. Deshalb handelt es sich technisch nicht um „Clientautorität“, daher auch der Name SyncDirection. Während der Besitzer-Client zum Beispiel NetworkTransform-Daten an den Server synchronisieren darf, könntest du jede Bewegung im OnDeserialize des Servers trotzdem validieren, bevor du sie anwendest und weitergibst.
