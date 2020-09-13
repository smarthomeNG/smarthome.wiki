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
- ws:// und wss:// Protokolle parallel unterstützen
- mehrere Nutzdaten Protokolle unterstützen (smartVISU, AdminGUI und weitere)
- der Zugriff auf das AdminGUI Protokoll soll genau wie der Zugriff auf die AdminAPI über JWT abgesichert werden
- da das Modul für die smartVISU ein 1-zu-1 Ersatz ist für das Plugin ist, wird das visu_smartvisu Plugin retired werden. Da die smartVISU bisher keine Nutzerverwaltung hat, wird das smartVISU Nutzdaten-Protokoll auch weiterhin ohne Authentifizierung arbeiten.
- Für Einsatz Szenarien von SmartHomeNG bei denen keine smartVISU Kommunikation benötigt wird, kann das Nutzdaten Protokoll für die smartVISU disabled werden, um die Sicherheit zu erhöhen


## Der Implementierungsstand

**Das Modul ist noch nicht auf github verfügbar**

Das Modul beherrscht bisher folgendes:
- ws:// und wss:// Protokolle
- Die Konfiguration kann über die AdminGUI erfolgen
- während der Entwicklungs-/Testphase sind die Ports hierfür mit den default Werten 3434 und 3435 vorgelegt (in der AdminGUI änderbar)
- Das smartVISU Protokoll ist bis auf folgende Requests/Befehle implementiert:
  - 'list_items' (wird für den normalen Visu Betrieb nicht benötigt)
  - 'list_logics' (wird für den normalen Visu Betrieb nicht benötigt)
  - Befehl 'url' von SmartHomeNG an smartVISU um eine bestimmte Visu Seite zur Anzeige zu bringen
  - Befehl 'dialog' von SmartHomeNG an smartVISU um einen Dialog zur Anzeige zu bringen
- Die Requests zum triggern, bzw. zum Enable/Disable von Logiken sind noch nicht getestet
- Das Update von **series** Daten ist zwar grundsätzlich implementiert, funktioniert jedoch noch nicht richtig

Getestet wurde das Modul mit smartVISU 2.9.2 und dem aktuellen develop Branch.
