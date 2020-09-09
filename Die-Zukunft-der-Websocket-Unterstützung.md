## Ist Zustand

Bisher werden Websockets in SmartHomeNG im Plugin visu_websocket implementiert.

Aktueller Status:
- Im Plugin ist das Protokoll implementiert, welches die smartVISU zur Kommunikation benötigt
- Das Plugin beherrscht nur entweder ws:// oder wss://, nicht jedoch beides gleichzeitig
- Das Plugin beherrscht keine Authentifizierung. Die Absicherung erfolgt nur über das Item Attribut visu_acl
- Für die AdminGUI könnten Websockets gut genutzt werden. Das bisherige Protokoll ist dafür jedoch nicht geeignet
- Eine Kopplung der AdminGUI zum Core über ein Plugin wäre keine sehr elegante Lösung


## Die Planung

Der Websocket Support soll über ein Modul erfolgen. Dieses Modul soll
- ws:// und wss:// parallel unterstützen
- mehrere Nutzdaten Protokolle unterstützen (smartVISU, AdminGUI und weitere)
- der Zugriff auf das AdminGUI Protokoll soll genau wie der Zugriff auf die AdminAPI über JWT abgesichert werden
- da das Modul für die smartVISU ein 1-zu-1 Ersatz ist, wird das visu_smartvisu Plugin retired werden
