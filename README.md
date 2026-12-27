# Winanz Web

Winanz Web bringt das Haushalts- und Finanzprogramm [Winanz](https://github.com/mischawhite98-bit/Winanz) auf iPhone, iPad und jeden Rechner im Haus. Es läuft auf einem eigenen Server bei dir zu Hause, deine Geräte öffnen es im Browser. Deine Daten bleiben verschlüsselt, auch der Server kann sie nicht lesen.

**Du hast nur einen Windows-Rechner oder Mac?** Dann nimm das normale [Winanz](https://github.com/mischawhite98-bit/Winanz). Das ist in fünf Minuten eingerichtet und braucht keinen Server.

## Das brauchst du

- einen Rechner mit Ubuntu Server 22.04 oder neuer und Intel- oder AMD-Prozessor, mit Internet und mindestens 1 GB freiem Platz
- das Passwort für die Datei. Du bekommst es von der Person, die dir diesen Link geschickt hat.
- iPhone und iPad mit iOS 16.4 oder neuer, am Rechner einen aktuellen Browser
- alle Geräte im selben Heimnetz

## Einrichten

Gib jeden grauen Kasten genau so ein und bestätige mit Enter. Alle Befehle laufen auf dem Server. Auf dem Rechner, von dem aus du dich anmeldest, wird nichts installiert.

**1. Am Server anmelden.** Direkt am Gerät oder von einem anderen Rechner aus: am Mac „Terminal“ öffnen, unter Windows „PowerShell“. NAME ist der Anmeldename am Server, ADRESSE zeigt dort der Befehl `hostname -I`, die erste Zahl.

```
ssh NAME@ADRESSE
```

**2. Winanz Web herunterladen** (71 MB).

```
curl -fLO https://github.com/mischawhite98-bit/Winanz-Web/releases/download/v0.13.0/winanz.enc
```

**3. Datei mit dem Passwort öffnen.** Beim Tippen ist nichts zu sehen, das ist normal. Erscheint „bad decrypt“, war das Passwort falsch. Dann den Befehl wiederholen.

```
openssl enc -d -aes-256-cbc -pbkdf2 -iter 1000000 -in winanz.enc -out winanz.tar.xz
```

**4. Prüfen, ob die Datei echt ist.**

```
sha256sum winanz.tar.xz
```

Es muss genau diese Zahl erscheinen, sonst nicht weitermachen:
`0b568c7359015513ea7f711b4f367b3dbea334fa8a23d923ce0f3e847d062adf`

**5. Installieren.** Gefragt wird nach dem Passwort des Servers. Läuft dort schon ein älteres Winanz Web, wird es ersetzt. Haushalt, Geräte und Zertifikat bleiben erhalten.

```
tar -xf winanz.tar.xz
```

```
sudo bash winanz-web-0.13.0/installieren.sh
```

**6. Kontrollieren.** Hier sollte „Winanz läuft“ stehen. Ab jetzt startet es von selbst mit dem Server.

```
winanz status
```

## iPhone, iPad oder Rechner verbinden

Diese zwei Schritte braucht jedes Gerät einmal.

**1. Sichere Verbindung einrichten.** Scanne den QR-Code mit dem Gerät, öffne die Seite in Safari und folge ihr. Am Rechner öffnest du die angezeigte Adresse. Die Prüfzahl auf dem Gerät muss mit der auf dem Server übereinstimmen, sonst brich ab.

```
winanz zertifikat
```

**2. Winanz öffnen.** Scanne den zweiten QR-Code, oder öffne die Adresse und tippe den Code ein. Jeder Code gilt für genau ein Gerät.

```
winanz code
```

Wähle zuerst „Erst einmal ansehen“ mit erfundenen Daten. Für den eigenen Haushalt klickst du danach am Rechner oben auf „Demo beenden“, auf iPhone und iPad tippst du auf „Eigenen Haushalt beginnen“. Sein Passwort kennt nur ihr, auch der Server nicht. Erstelle deshalb gleich ein Notfallblatt in den Einstellungen.

**Als App auf iPhone und iPad:** In Safari auf „Teilen“ und dann auf „Zum Home-Bildschirm“. Das neue Symbol fragt einmal nach einem eigenen Code.

## Danach

- **Updates** bietet Winanz selbst auf der Webseite an, ohne Konsole.
- **Feste Adresse:** Schalte in der FRITZ!Box unter „Heimnetz“, „Netzwerk“ beim Server „immer die gleiche IPv4-Adresse zuweisen“ ein.
- **Sicherheit:** Lege im Router keine Portfreigabe für Winanz an.

## Wenn etwas nicht klappt

Meldet der Server „command not found“ oder „xz: Cannot exec“, fehlt ein Hilfsprogramm. Gib das ein und wiederhole den Schritt:

```
sudo apt update && sudo apt install -y curl openssl xz-utils
```

Die letzten Meldungen von Winanz zeigt `winanz protokoll`, einen Neustart macht `winanz neustart`.

## Dateien und Lizenz

Zum Einrichten reicht die Datei `winanz.enc` aus Schritt 2. Neuere Versionen und die übrigen Dateien unter [Releases](https://github.com/mischawhite98-bit/Winanz-Web/releases) lädt Winanz Web danach selbst.

Winanz Web steht unter der GPL 3 und nutzt unter anderem Qt 6, Poppler, qpdf, SQLite und libsodium. Die Lizenzhinweise liegen nach dem Entpacken im Ordner `winanz-web-0.13.0`. Der vollständige Quellcode liegt als eigene Datei daneben. Zum Benutzen von Winanz Web brauchst du ihn nicht. Er öffnet sich mit demselben Passwort:

```
curl -fLO https://github.com/mischawhite98-bit/Winanz-Web/releases/download/v0.13.0/winanz-quellcode.enc
```

```
openssl enc -d -aes-256-cbc -pbkdf2 -iter 1000000 -in winanz-quellcode.enc -out winanz-quellcode.tar.xz
```

```
tar -xf winanz-quellcode.tar.xz
```
