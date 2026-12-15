# Pong

Ein einfaches Beispiel für „Wie man ein Mehrspielerspiel mit Mirror baut“ ist Pong, das im AssetStore-Paket von Mirror enthalten ist. Es zeigt die Verwendung von NetworkManager, NetworkManagerHUD, NetworkBehaviour, NetworkIdentity, NetworkTransform, NetworkStartPosition und NetworkingAttributes.

![](<../../.gitbook/assets/image (78).png>)

## Anzahl der Spieler festlegen <a href="#setting-the-number-of-players" id="setting-the-number-of-players"></a>

Sehen wir uns zuerst das NetworkManager-Objekt in der Hauptszene an. Wenn du die NetworkManager-Komponente zu einem GameObject hinzufügst, sind bereits einige Standardeinstellungen gesetzt (**Don't destroy on Load**, **Run in Background**, ...). Für Pong beträgt die maximale Spieleranzahl 2, daher ist auch die Einstellung **Network Info/Max connections** 2. Da es in diesem Beispiel keine weiteren Szenen gibt (Room-, Online- oder Offline-Szene), bleiben die Eigenschaften **Offline Scene** und **Online Scene** leer.

## Den Spieler erstellen <a href="#creating-the-player" id="creating-the-player"></a>

Außerdem braucht jeder Spieler einen Schläger zum Spielen. Jeder Spieler, der dem Spiel beitritt, erhält sein eigenes steuerbares Objekt, das ihn im Spiel repräsentiert. Dieses GameObject heißt _PlayerObject_. Um das _PlayerObject_ zu spawnen, muss ein Prefab erstellt werden, das mindestens eine NetworkIdentity-Komponente mit aktivierter Option **Local Player Authority** enthält. **Local Player Authority** erlaubt dem Spieler, die Eigenschaften des GameObjects zu steuern und zu ändern (z. B. für die Bewegung). Der NetworkManager braucht eine Referenz auf dieses Prefab, die unter **Spawn Info/Player Prefab** liegt. Damit die Spielerbewegung über das Netzwerk synchronisiert wird, enthält das Spieler-Prefab außerdem eine NetworkTransform.

![](<../../.gitbook/assets/image (110).png>)

## Startposition der Spieler <a href="#player-start-position" id="player-start-position"></a>

Die Hauptszene enthält 2 GameObjects, die nur eine NetworkStartPosition-Komponente haben (die GameObjects RacketSpawnLeft und RacketSpawnRight in der Szene). Diese Transforms registriert der NetworkManager automatisch als Spawnpositionen.

![](<../../.gitbook/assets/image (91).png>)

## Das Netzwerk einrichten <a href="#setting-up-the-network" id="setting-up-the-network"></a>

Eine sehr praktische Komponente zum Aufbauen und Testen von Verbindungen ist das [Network Manager HUD](../components/network-manager-hud.md). Es bietet grundlegende Funktionen, um ein Spiel als Client, Server oder Host (Client und Server gleichzeitig) zu starten. Er benötigt die Network-Manager-Komponente.

<figure><img src="../../.gitbook/assets/image (40).png" alt=""><figcaption><p>Network Manager HUD</p></figcaption></figure>

## Der Ball von Pong <a href="#the-ball-of-pong" id="the-ball-of-pong"></a>

Der Ball steht bei Pong im Mittelpunkt, da man mit ihm Punkte erzielt. Bei seiner NetworkIdentity-Komponente ist weder **Server Only** noch **Local Player Authority** aktiviert, da er von der Physik-Engine des Servers bewegt wird und von den Spielern beeinflusst werden kann. Wie beim _PlayerObject_ wird die Position über NetworkTransform synchronisiert. Bei mehreren Szenen kann der Ball vom NetworkManager gespawnt werden, aber um dieses Beispiel einfach zu halten, ist er direkt in der Hauptszene platziert.
