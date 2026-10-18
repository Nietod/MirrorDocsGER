---
description: Kurzer Überblick über Mirrors RTT und wie du sie in deinem Spiel verbesserst.
---

# Round Trip Time (RTT)

###

### RTT verstehen

{% hint style="info" %}
**Round Trip Time (RTT)** ist die Zeit, die eine Nachricht zur Gegenseite und wieder zurück braucht.\
Die RTT hängt immer von zwei Faktoren ab:

1. **Latenz:** Netzwerknachrichten brauchen etwas Zeit, um über das Internet zu reisen.
2. **Update-Intervall:** Nachrichten müssen verarbeitet und zur Gegenseite zurückgeschickt werden. Ist die Update-Rate deines Servers niedrig, fällt die RTT hoch aus.
{% endhint %}

Mirror berechnet die Round Trip Time auf dem Client und auf dem Server:

* Clients finden sie in `NetworkTime.rtt`.
* Server finden sie in jeder `NetworkServer.connection.rtt` (für jede Verbindung unterschiedlich).

Wenn du die **RTT** in deinem Spiel anzeigen möchtest, kannst du unsere Komponente `NetworkPingDisplay` verwenden.



### RTT auf dem lokalen Rechner

Wenn du unsere Tanks-Demo mit einem Server und einem Client auf demselben Computer startest, siehst du eine durchschnittliche RTT von etwa 8 ms:

<figure><img src="../../.gitbook/assets/2023-07-18 - rtt 8ms.png" alt=""><figcaption><p>Eine Update-Rate von 60 Hz ergibt 8 ms RTT</p></figcaption></figure>

Das mag zunächst seltsam wirken: 8 ms sind zwar nicht viel, aber trotzdem nicht so niedrig, wie du es auf deinem lokalen Computer erwarten würdest. Pakete brauchen sicher keine 8 ms, um durch deinen Arbeitsspeicher zu wandern.

Der Grund dafür ist einfach: Standardmäßig ist Mirrors NetworkManager.sendInterval auf 60 Hz eingestellt.

Das bedeutet, dass Netzwerk-Updates alle 16 Millisekunden stattfinden (1 Sekunde / 60).

RTT-Nachrichten können während eines Updates ankommen oder während der 16 ms Wartezeit bis zum nächsten Update.

Im Durchschnitt ergeben sich dadurch 8 Millisekunden Wartezeit für jede RTT-Nachricht.

Deshalb zeigt das obige Bild eine RTT von etwa 8 ms auf deinem lokalen Rechner.

### RTT optimieren

Ein Sendeintervall von 60 Hz ist ein vernünftiger Kompromiss zwischen Bandbreite (je häufiger du sendest, desto höher die Bandbreitenkosten) und RTT. Wenn du mehr Bandbreite gegen eine niedrigere RTT eintauschen möchtest:

* Erhöhe sendInterval auf 120 Hz oder mehr
* Stelle sicher, dass VSync deaktiviert ist (läuft dein Bildschirm mit 60 Hz, begrenzt VSync deine Update-Rate auf 60 Hz)
* Stelle sicher, dass dein Spiel schnell genug läuft (ist deine CPU zu langsam für 120 Hz, kann deine Senderate offensichtlich nicht 120 Hz betragen)

Mit einer extremen Senderate und Framerate bringen wir die RTT der Tanks-Demo auf unserem lokalen Rechner problemlos auf 1 bis 2 ms. Für ein Spiel in Entwicklung wird das natürlich nicht empfohlen:

<figure><img src="../../.gitbook/assets/2023-07-18 - rtt 2ms.png" alt=""><figcaption></figcaption></figure>

