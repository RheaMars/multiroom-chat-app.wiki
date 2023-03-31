# Ziel

Wir wollen einen Multi-Room-Text-Chat auf Basis von WebRTC implementieren. 
- Mehrere Personen (auch mehr als zwei) können per Web-Chat miteinander schreiben.
- Die teilnehmenden Personen finden über einen virtuellen Raum zusammen.
- Vermutlich benötigen wir eine Datenbank, um die geöffneten Räume zu speichern.

Einschränkungen in Version 1:
- Wenn der letzte Teilnehmer den Chat verlassen hat, sind auch geschriebene Texte verloren - wir speichern diese nicht in der DB.
- Die virtuellen Räume sind in Version 1 nicht geschlossen: Wer den Namen des Raumes kennt, kann somit dem Raum auch beitreten.
- Unser Frontend wird simpel: Man sieht den Nachrichtenverlauf und es gibt eine Text-Area und einen Submit-Button für das Versenden einer Nachricht in den Chat.

Flow:
* User1 kommt auf Webseite
* Splash-Screen: Auswahl zwischen "Chat-Raum eröffnen" und "Chat-Raum beitreten"
* "Chat-Raum beitreten":
* * User1 sieht eine Liste von geöffneten Räumen und kann einen davon auswählen
* * Vor dem Beitritt muss er seinen Namen eingeben
* * Nach Beitritt sieht User1 nur neue Nachrichten und nicht den alten Nachrichtenverlauf
* * User1 sieht die Namen aller anderen Anwesenden
* "Chat-Raum eröffnen":
* * Vergabe eines Namens für den Chat-Raum durch den User? (Oder optional auch vorgenerierter Name?)
* * Eingabe von Namen des User
* * Klick auf "Chat starten"
* * Von nun an können sich andere Clients mit dem Raum verbinden (anhand von dem Raum-Name)

Technologien:
* WebRTC
* In einem ersten Schritt Text-Chat, dann auch Video-Chat, dann ggf. Übertragen von Drag-Drops in Realtime
Siehe 
* https://webrtc.github.io/samples/
* https://www.tutorialspoint.com/webrtc/webrtc_text_demo.htm
* https://blog.logrocket.com/creating-chat-application-with-webrtc/ (mit React)