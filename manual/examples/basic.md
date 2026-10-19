# Basic

Das Basic-Beispiel zeigt, wie du UI-Objekte vom Spieler-Objekt aus mit lokal instanziierten `PlayerUI`-Prefabs, [SyncVars](../guides/synchronization/syncvars.md) und Events verwaltest.

<div align="left">

<img src="../../.gitbook/assets/image (2).png" alt="">

</div>

Das Canvas der Szene hat ein `CanvasUI`-Skript mit Referenzen auf seine Kind-Objekte:

<div align="left">

<img src="../../.gitbook/assets/image (4).png" alt="Canvas der Szene">

</div>

Das `PlayerUI`-Prefab ist ein UI-Fragment mit einem `PlayerUI`-Skript, das Referenzen auf seine eigenen Kind-Objekte hat:

<div align="left">

<img src="../../.gitbook/assets/image (36).png" alt="PlayerUI-Prefab">

</div>

Das Player-Skript auf dem Spieler-Objekt hat eine Referenz auf das `PlayerUI`-Prefab und drei `SyncVars`:

<div align="left">

<img src="../../.gitbook/assets/image (19).png" alt="Spieler-Objekt">

</div>

Das Player-Skript hat außerdem drei Events, die von den [SyncVar Hooks](../guides/synchronization/syncvar-hooks.md) ausgelöst werden:

```
public event System.Action<int> OnPlayerNumberChanged;
public event System.Action<Color32> OnPlayerColorChanged;
public event System.Action<int> OnPlayerDataChanged;
```

Wenn das Spieler-Objekt auf dem Client gespawnt wird, wird über die Referenzen im `CanvasUI`-Skript ein `PlayerUI` als Kind-Objekt des `PlayersPanel` im Canvas instanziiert und die Methode `SetPlayer` mit der zugehörigen Referenz auf das Player-Skript aufgerufen. Das `PlayerUI`-Skript abonniert die obigen Events und aktualisiert seine UI-Elemente, sobald die `SyncVars` vom Server aktualisiert werden.
