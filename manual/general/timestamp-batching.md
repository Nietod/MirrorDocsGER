# Zeitstempel-Batching

Schauen wir uns an, wie Mirror Nachrichten verschickt.

## Batching

Jede Nachricht, die du sendest, wird bis zum Ende des Frames gebündelt, um Bandbreite und Transportaufrufe zu minimieren. Wenn du zum Beispiel viele Nachrichten mit je 10 Byte sendest, können wir meist \~120 davon in einen Batch von **MTU**-Größe mit etwa 1200 Byte packen.

Für den Transport ist es recht praktisch, Nachrichten in Blöcken von 1200 Byte zu versenden _(siehe_ [_MTU_](https://en.wikipedia.org/wiki/Maximum\_transmission\_unit)_)_. Nachrichten, die größer als die **MTU** sind, werden als einzelner Batch gesendet. Genau genommen legt der Transport über `Transport.GetBatchThreshold()` die Batchgröße fest, die Mirror anstrebt.

Das Batching in Mirror ist bidirektional. Das heißt, dass sowohl der Client als auch der Server ihre Nachrichten bündeln und am Ende des Frames abschicken.

{% hint style="success" %}
Kurz gesagt reduziert Batching die Bandbreite erheblich und verbessert die Leistung.
{% endhint %}

## Zeitstempel

Für manche Netzwerkkomponenten ist es nützlich, genau zu wissen, wann eine Nachricht _von der Gegenseite gesendet wurde_.

`NetworkTransform` empfängt zum Beispiel die Positionen des Servers und interpoliert dann zwischen ihnen. Für eine flüssige Interpolation müssen wir genau rekonstruieren, was auf dem Server passiert ist. Dafür müssen wir wissen, _wann_ sich ein Objekt auf dem Server an einer bestimmten Position befand.

Die naheliegende Lösung ist, jedes Mal sowohl `timestamp` als auch `position` zu senden:

```csharp
[Rpc]
public void RpcPositionUpdate(float timestamp, Vector3 position)
{
    // ...
}
```

Genau das hat eine frühe Version unserer neuen `NetworkTransform`-Komponente getan.

Der obige Code kostet erheblich Bandbreite, denn zu jeder Positionsnachricht müssen wir zusätzlich einen `float` mit 4 Byte senden (oder besser noch einen `double` mit 8 Byte für höhere Genauigkeit). Bei der Synchronisation großer Welten würde sich die Bandbreite schnell summieren.

`NetworkTransform` ist nur eine von vielen Komponenten. Mehrere andere brauchen eventuell ebenfalls Zeitstempel, was die Bandbreite noch weiter erhöhen würde.

Um es einfacher zu machen, fügt Mirror jedem Batch einen `timestamp` _mit 8 Byte_ in `double`-_Genauigkeit_ hinzu. Statt ihn in jede Nachricht aufzunehmen, fügen wir ihn nur einmal pro Batch von \~1200 Byte ein, was bei der Bandbreite kaum auffällt.

Für jeden Nachrichtenhandler in Mirror kannst du den Zeitstempel des Batches, mit dem die Nachricht angekommen ist, über `NetworkConnection.remoteTimeStamp` abrufen.

* Auf dem **Client** kommen alle Objektdaten in Nachrichten bzw. Batches vom Server an. Daher kannst du jederzeit über `NetworkClient.connection.remoteTimeStamp` herausfinden, wann der `Rpc`-, `OnDeserialize`- oder `OnMessage`-Handler eines Objekts vom Server gesendet wurde.
  * Beachte, dass wir auf dem Client nicht die `connectionToServer` eines Objekts verwenden, weil nur Objekte im Besitz eines Spielers eine Verbindung zum Server haben. Stattdessen nutzen wir die Verbindung des Clients zum Server, `NetworkClient.connection`, die garantiert immer vorhanden ist.
* Auf dem **Server** erhalten nur Objekte im Besitz eines Spielers Nachrichten von Spielerverbindungen. Daher kannst du jederzeit über `connectionToClient.remoteTimeStamp` herausfinden, wann der `Cmd`-, `OnDeserialize`- oder `OnMessage`-Handler eines Objekts vom Client gesendet wurde.

{% hint style="info" %}
**Zeitstempel-Batching** ist Mirrors einzigartiger Ansatz für universelle Weltsynchronisation. \
\
Quakes Delta Snapshots sind zum Beispiel ideal für Ego-Shooter, bei denen die ganze Welt in eine einzige Weltzustandsnachricht passt, eignen sich aber weniger für größere Welten in MMO-Größe mit vielen Entitäten. Oder vielleicht arbeitest du an einem Mehrspieler-Textadventure mit kaum Weltzustand, aber trotzdem vielen Netzwerknachrichten.\
\
**Zeitstempel-Batching** passt gut in die Architektur von Mirror. Es soll dir helfen, die Bandbreite zu senken, egal an welcher Art von Projekt du arbeitest.
{% endhint %}
