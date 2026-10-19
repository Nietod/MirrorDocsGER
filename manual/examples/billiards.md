# Billiards

<figure><img src="../../.gitbook/assets/2023-08-12 - Prediction demo.png" alt=""><figcaption></figcaption></figure>

**Mirror** enthält eine einfache **Billard**-Demo für Mehrspieler.

Ziehe die weiße Kugel mit der Maus, um Kraft auszuüben.

Billard ist überraschend einfach umzusetzen, was diese Demo ideal für Einsteiger macht!

Außerdem können wir mit dieser Demo `Client Side Prediction` und Reconciliation testen:

* derzeit wird CmdApplyForce an den Server gesendet und die Clients sehen die Wirkung erst etwas später (Latenz)
* künftig zeigt die Vorhersage die Wirkung sofort, mit (im Idealfall) nur sehr wenigen Korrekturen

Die Demo ist absichtlich extrem einfach gehalten, ohne Regeln oder Spielzüge.

So können wir Kraft ausüben und die Physik ohne lange Wartezeit testen.
