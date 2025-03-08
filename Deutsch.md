
Deutsch
Was macht dieser Bot?

AntiscamBot ist ein Discord-Bot, der entwickelt wurde, um Regeln innerhalb eines Discord-Servers zu überwachen und durchzusetzen. Der Bot hat folgende Funktionen:

    Er erkennt und löscht Nachrichten, die verbotene Wörter oder Links enthalten.
    Er erteilt eine Warnung und setzt einen temporären Timeout für Benutzer, die gegen die Regeln verstoßen.
    Erlaubt Administratoren, verbotene Wörter und Links über Befehle hinzuzufügen.
    Sendet Warnungen in einen festgelegten Warnkanal.

Funktionen

    Setup-Befehl: Ermöglicht es Administratoren, eine Rolle für den Bot festzulegen.
    Add Word Command: Ermöglicht es Admins, neue verbotene Wörter hinzuzufügen.
    Add Link Command: Ermöglicht es Admins, neue verbotene Links hinzuzufügen.
    Timeout für Verstöße: Wenn ein Benutzer eine Nachricht mit einem verbotenen Wort oder Link sendet, wird die Nachricht gelöscht und der Benutzer für 1 Stunde in einen Timeout versetzt.

Schritte zur Einrichtung des Bots

    Abhängigkeiten installieren:
        Stellen Sie sicher, dass Node.js installiert ist.
        Führen Sie npm install aus, um die erforderlichen Abhängigkeiten (wie discord.js) zu installieren.

    Erstellen und Konfigurieren der Datei config.json:
        Erstellen Sie eine Datei namens config.json im selben Verzeichnis wie der Bot.
        Fügen Sie den Bot-Token, die Client-ID, die Guild-ID und die Warnkanal-ID hinzu. Beispiel:

{
    "botToken": "YOUR_BOT_TOKEN",
    "clientId": "YOUR_CLIENT_ID",
    "guildId": "YOUR_GUILD_ID",
    "warnChannel": "YOUR_WARN_CHANNEL_ID"
}

Erstellen der erforderlichen JSON-Dateien:

    banned_words.json: Eine Liste verbotener Wörter (initialerweise ein leeres Array).
    banned_links.json: Eine Liste verbotener Links (initialerweise ein leeres Array).
    hit.json: Verfolgt Verstöße von Benutzern (initialerweise ein leeres Objekt).

Bot starten:

    Verwenden Sie node bot.js (oder den Namen Ihres Bot-Skripts), um den Bot zu starten.

Verwendung der Slash-Befehle:

    /setup: Richten Sie die Bot-Rolle für Berechtigungen ein wer die Befehle des bots nutzen darf.
    /addword: Fügen Sie ein verbotenes Wort hinzu.
    /addlink: Fügen Sie einen verbotenen Link hinzu.