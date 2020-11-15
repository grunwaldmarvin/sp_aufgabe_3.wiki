**Scanning Methode**

Damit man sich im Spiel teleportieren kann ohne das man mit einem Objekt kollidiert müssen wir den Bereich über des Ortes scannen wohin wir teleportiert werden. Um den Bereich zu scannen müssen wir ein Objekt erschaffen welches für uns scannt ob eine Kollision vorliegt oder nicht.


***
_Skizze [Normales Spiel]<br>_
<img src="https://i.ibb.co/DzypLwr/normales-spiel.jpg" width="400" height="300" /><br>
<br>
Hier sehen wir den Spieler (Ellipse) und die herunterfallenden Blöcke. Anhand des Bildes kann man erkennen das dort 3 Blöcke sind die nicht gerade geeignet sind für die Teleportation. <br>
<br>**_Siehe hier_**<br>
<img src="https://i.ibb.co/8MRL0ZN/erkl-rung1.jpg" width="400" height="300" /><br>
<br>

***
Damit die Teleportation ohne Kollision erfolgt, muss die Funktion zuerst wissen ob der Ort frei ist oder nicht. Dafür müssen wir ein Objekt erstellen. Dieses Objekt soll ein Rechteck sein. Dieses Rechteck "scannt" dann zufällige X-Achsen-Werte ob eine Kollision vorliegt oder nicht. Man sollte dieses Rechteck auch höher machen damit man auch eine bevorstehende Kollision vermeiden kann.<br>
### <br>Bildliche Erklärung<br>
Hier ist eine Teleportation nicht möglich. Hier wird der Spieler mit dem Objekt kollidieren.<br>
<img src="https://i.ibb.co/8jpZ5v4/beispiel1.jpg" width="400" height="300" /><br>
<br>
Hier wird der Spieler auch mit dem Objekt kollidieren.<br>
<img src="https://i.ibb.co/NtDvJhC/beispiel2.jpg" width="400" height="300" /><br>
<br>
Aber hier ist der Spieler vor Objekten sicher. Zu dieser Position wird der Spieler dann teleportiert.<br>
<img src="https://i.ibb.co/C6v0mHV/beispiel3.jpg" width="400" height="300" /><br>
<br>
### Resultat<br>
<img src="https://i.ibb.co/whjTZmN/beispiel4.jpg" width="400" height="300" /><br>
<br>