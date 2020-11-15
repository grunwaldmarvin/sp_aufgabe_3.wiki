Um ein Sprite zu animieren, brauchen wir von der Animation "Einzelbilder". Für diese Situation werden wir 8 Einzelbilder nehmen. Diese ergeben eine "Idle-Animation" (Animation wenn man nichts tut).

***
## Array Methode
Die Array Methode arbeitet wie der Name schon sagt mit Arrays. In diesem Array werden die Bilder geladen die wir für die Animation benötigen.<br>
```python
self.mein_array = []
self.mein_array.append(pygame.image.load(os.path.join(Settings.images_path, "idle1.png")))
self.mein_array.append(pygame.image.load(os.path.join(Settings.images_path, "idle2.png")))
self.mein_array.append(pygame.image.load(os.path.join(Settings.images_path, "idle3.png")))
self.mein_array.append(pygame.image.load(os.path.join(Settings.images_path, "idle4.png")))
self.mein_array.append(pygame.image.load(os.path.join(Settings.images_path, "idle5.png")))
self.mein_array.append(pygame.image.load(os.path.join(Settings.images_path, "idle6.png")))
self.mein_array.append(pygame.image.load(os.path.join(Settings.images_path, "idle7.png")))
self.mein_array.append(pygame.image.load(os.path.join(Settings.images_path, "idle8.png")))
```
Damit werden alle benötigten Bilder in das Array geladen.<br>

***
Um nun die Standanimation zu programmieren brauchen wir noch eine Variable mit der Zahl "0".<br>
```python
array_index = 0
```
Diese Variable benutzen wir um die Bilder aus dem Array zu laden.<br>
```python
image = mein_array[array_index]
```
Damit das ganze animiert wird, müssen wir den "array_index" erhöhen. Der Index muss aber wieder auf 0 gesetzt werden sobald er die maximale Anzahl an Bildern erreicht hat. Dies sollte in der "update" Funktion vom Spieler passieren.<br>
```python
array_index += 0.2
if array_index >= len(mein_array):
   array_index = 0
image = mein_array[int(array_index)]
```
Wieso wird int(array_index) benutzt? Der Index wird mithilfe von einem Float hoch gezählt. Da eine Liste keine Floats übernimmt müssen wir den Index als Integer konvertieren. Das hat aber einen Sinn.<br>
Mit Hilfe der Floats können wir die Geschwindigkeit der Animation bestimmen. Siehe folgendes: (Konvertierung FLOAT zu INT)<br>
0.1 = 0<br>
0.2 = 0<br>
0.3 = 0<br>
0.4 = 0<br>
0.5 = 0<br>
0.6 = 0<br>
0.7 = 0<br>
0.8 = 0<br>
0.9 = 0<br>
1.0 = 1<br>
1.1 = 1<br>
1...= 1<br>

