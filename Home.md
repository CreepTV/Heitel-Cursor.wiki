![moin](https://wiki.dxra.de/images/9/95/HeitelCursorAnwendungV3BetaVersion.png?20250210194832)
# Heitel Cursors Anwendung
## Beschreibung:

Die Heitel Cursors Anwendung ist ein Python-basiertes Programm, das es Benutzern ermöglicht, benutzerdefinierte Cursor und Soundeinstellungen auf ihrem Windows-System zu verwalten. Die Anwendung bietet eine grafische Benutzeroberfläche (GUI) mit verschiedenen Funktionen, darunter das Setzen eines benutzerdefinierten Cursors, das Zurücksetzen auf den Standard-Cursor und das Anpassen der Lautstärke für Soundeffekte.

## Hauptfunktionen:

### Benutzerdefinierter Cursor:

Die Anwendung lädt einen benutzerdefinierten Cursor von einer angegebenen URL herunter und ermöglicht es dem Benutzer, diesen Cursor auf seinem System zu setzen.
Der Benutzer kann den benutzerdefinierten Cursor mit einem Klick auf die Schaltfläche "Heitel Cursor setzen" aktivieren.
Eine Benachrichtigung wird angezeigt, um den Benutzer über den Erfolg oder Misserfolg des Vorgangs zu informieren.
Standard-Cursor wiederherstellen:

Der Benutzer kann den Standard-Cursor seines Systems wiederherstellen, indem er auf die Schaltfläche "Standard-Cursor wiederherstellen" klickt.
Eine Benachrichtigung wird angezeigt, um den Benutzer über den Erfolg des Vorgangs zu informieren.
Soundeinstellungen:

Die Anwendung bietet eine Lautstärkeregelung für Soundeffekte, die bei bestimmten Aktionen abgespielt werden.
Der Benutzer kann die Lautstärke über einen Schieberegler anpassen, und die aktuelle Lautstärke wird in Prozent angezeigt.
Benachrichtigungen:

Die Anwendung zeigt Benachrichtigungen an, um den Benutzer über verschiedene Aktionen und deren Ergebnisse zu informieren.
Benachrichtigungen enthalten ein Bild und Text und werden für eine kurze Zeit angezeigt, bevor sie automatisch entfernt werden.
## Technische Details:

**Programmiersprache:** Python
Bibliotheken:
[ctypes](vscode-file://vscode-app/c:/Users/Marco/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html), [win32gui](vscode-file://vscode-app/c:/Users/Marco/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html), [win32con](vscode-file://vscode-app/c:/Users/Marco/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): Für die Verwaltung von Cursors und Systemparametern.
[os](vscode-file://vscode-app/c:/Users/Marco/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html), [urllib.request](vscode-file://vscode-app/c:/Users/Marco/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): Für Dateiverwaltung und Herunterladen von Dateien.
[customtkinter](vscode-file://vscode-app/c:/Users/Marco/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): Für die Erstellung der grafischen Benutzeroberfläche.
[PIL (Pillow)](vscode-file://vscode-app/c:/Users/Marco/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): Für die Bildverarbeitung.
[pygame](vscode-file://vscode-app/c:/Users/Marco/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html): Für das Abspielen von Soundeffekten.
Dateien und URLs:

Zielpfad für Downloads: Documents/HerrHeitel
Heruntergeladene Dateien:
HeitelCursorNormal.cur: Benutzerdefinierter Cursor
HeitelCursorsLogo.png: Logo-Bild
HeitelCursorsWindowIcon.ico: Fenster-Icon
HeitelHardwareSounde.mp3: Sounddatei
Installation und Ausführung:

Stellen Sie sicher, dass Python und die erforderlichen Bibliotheken installiert sind.
Laden Sie die Anwendung herunter und führen Sie das Skript [HeitelCursorV2.py](vscode-file://vscode-app/c:/Users/Marco/AppData/Local/Programs/Microsoft%20VS%20Code/resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) aus.
Die Anwendung lädt die erforderlichen Dateien herunter und startet die grafische Benutzeroberfläche.
Hinweis: Diese Anwendung ist für Windows-Systeme konzipiert und nutzt spezifische Windows-APIs, um Cursors und Systemparameter zu verwalten.