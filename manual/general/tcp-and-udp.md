# TCP und UDP

TCP und UDP sind beides Protokolle zum Senden von Informationen über das Internet. Tatsächlich sind sie die beiden am häufigsten verwendeten Internetprotokolle der Welt: TCP wurde in den 1970er Jahren entwickelt, während UDP in den 1980er Jahren eingeführt wurde. Wichtig sind jedoch zwei wesentliche Unterschiede zwischen TCP- und UDP-Kommunikation:

* TCP bringt eine eingebaute Zuverlässigkeit mit und stellt sicher, dass Daten korrekt von A nach B gelangen, geht dabei aber mit einer höheren Latenz einher.
* UDP hat bei der Datenübertragung eine niedrigere Latenz, doch das reine Protokoll ist von Natur aus unzuverlässig und garantiert nicht, dass Daten korrekt von A nach B gelangen.

## [TCP (Transmission Control Protocol)](https://en.wikipedia.org/wiki/Transmission\_Control\_Protocol) <a href="#tcp-transmission-control-protocol" id="tcp-transmission-control-protocol"></a>

Wie bereits erwähnt ist TCP eines der beliebtesten Protokolle im Internet. TCP wird für HTTP, SSH, FTP und viele weitere Anwendungen genutzt. Die Kernfunktionen von TCP machen es Programmierern leicht, mit dem Protokoll zu arbeiten, da sie sicher sein können, dass Daten korrekt von A nach B gelangen. Doch auch wenn das großartig klingt, kann es zu höherer Latenz führen, wenn Verbindungen gestört sind oder stark schwanken.

In Spielen eignet sich TCP besser für langsamere Spiele, bei denen die Latenz nicht wichtig ist, die Spieldaten aber schon.

### Die wichtigsten Merkmale <a href="#key-features-include" id="key-features-include"></a>

* **Zuverlässig:** Anwendungen müssen sich nicht um fehlende Pakete kümmern. Geht ein Paket verloren, sendet TCP es erneut. Alle Daten werden entweder erfolgreich übertragen oder du erhältst einen Fehler und die Verbindung wird geschlossen.
* **Geordnet:** TCP garantiert, dass jede Nachricht in der Reihenfolge ankommt, in der sie gesendet wurde. Wenn du „a“ und dann „b“ sendest, erhältst du auf der anderen Seite ebenfalls „a“ und dann „b“.
* **Verbindungsorientiert:** TCP kennt das Konzept einer Verbindung. Eine Verbindung bleibt offen, bis entweder der Client oder der Server beschließt, sie zu schließen. Sowohl Client als auch Server werden benachrichtigt, wenn die Verbindung endet.
* **Überlastkontrolle:** Wird ein Server überlastet, drosselt TCP den Datenfluss, um einen Überlastkollaps zu vermeiden.

### Transports mit TCP-Protokoll <a href="#transports" id="transports"></a>

* [Telepathy](../transports/telepathy-transport.md)
* [WebSockets](../transports/websockets-transport/)

## [UDP (User Datagram Protocol)](https://en.wikipedia.org/wiki/User\_Datagram\_Protocol) <a href="#udp-user-datagram-protocol" id="udp-user-datagram-protocol"></a>

UDP wird für Echtzeitanwendungen wie schnelle Actionspiele oder Voice over IP (VoIP) genutzt, bei denen niedrige Latenz wichtiger ist als Zuverlässigkeit. Beispiele für Anwendungen sind Skype, Discord, Zoom und viele weitere.&#x20;

In Spielen lässt sich die rohe Leistung von UDP nutzen, um genauer zu steuern, wie Daten gesendet werden, sodass unkritische Daten schneller verschickt werden können. Dadurch eignet sich UDP besser für schnelle Spiele, bei denen die Latenz zwischen Server und Client wichtig ist und sich das Spiel erholen kann, wenn einige Pakete verloren gehen.

### Die wichtigsten Merkmale <a href="#key-features-include-1" id="key-features-include-1"></a>

* **Niedrige Latenz:** UDP ist schneller, weil es nicht darauf warten muss, dass die Gegenseite Pakete bestätigt. Stattdessen kann es einfach ein neues Datenpaket nach dem anderen senden. Es wird auch als „Schrotflinten“-Protokoll bezeichnet, da es Daten einfach in Richtung der Clients abfeuert, ohne zu garantieren, dass sie tatsächlich ankommen.
* **Kanalunterstützung:** Kanäle ermöglichen verschiedene Übertragungsarten. Je nach Implementierung kann ein Kanal für kritische Daten genutzt werden, die ihr Ziel erreichen müssen, während ein anderer Kanal Daten nach dem Prinzip „Senden und vergessen“ ganz ohne Zuverlässigkeit überträgt.
* **Verschiedene Pakettypen:** Je nach Implementierung auf Basis des UDP-Protokolls bieten manche Transports unterschiedliche Methoden zum Senden von Paketen an, etwa Reliable Ordered, Reliable Unordered, Unreliable und weitere. Die Reliable-Übertragung über UDP hängt von der Implementierung ab, orientiert sich aber meist am Zuverlässigkeitssystem von TCP.

### Transports mit UDP-Protokoll <a href="#transports-1" id="transports-1"></a>

* [Ignorance](../transports/ignorance.md)
* [KCP](../transports/kcp-transport.md)
* [LiteNetLib](../transports/litenetlib-transport.md)

## Die Wahl liegt bei dir <a href="#the-choice-is-yours" id="the-choice-is-yours"></a>

Mirror ist transportunabhängig. Transports lassen sich einfach zu deinem NetworkManager-GameObject hinzufügen. Standardmäßig liefert Mirror einen [KCP](../transports/kcp-transport.md)-Transport _(alle Plattformen außer WebGL)_ und einen [WebSocket](../transports/websockets-transport/)-Transport _(WebGL)_ mit. Mehr zu Transports findest du auf der Seite [Transports](../transports/).

Wähle den Transport, der für dich und dein Spiel am besten funktioniert. Wir empfehlen, das Netzwerkverhalten deines Spiels mit einem Profiler zu untersuchen und echte Messwerte zu sammeln, bevor du dich endgültig entscheidest.
