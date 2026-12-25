# Marea

Fotos und Dateien zwischen Windows und Android im lokalen Netzwerk übertragen. Marea unterstützt die Kopplung per QR-Code, die Ordnerfreigabe und den direkten Dateiempfang.

**[Aktuelle Version herunterladen](https://github.com/suebi76/marea-releases/releases/latest)**

| Gerät | Datei | Installation |
| --- | --- | --- |
| Windows x64 | `Marea-…-Windows-x64.zip` | ZIP vollständig entpacken und `Marea.exe` starten. Die Anleitung und Lizenztexte liegen im selben Ordner. |
| Android ab 10 | `Marea-….apk` | Die APK auf dem Smartphone öffnen. Eine vorhandene Installation über „Aktualisieren“ beibehalten. |

Die Windows-App ist portabel und hat keine öffentliche Herausgebersignatur. Die Android-App ist mit dem Marea-Schlüssel signiert. Für die APK kann Android die Freigabe der Installationsquelle anfordern. Diese lässt sich danach wieder entziehen.

## Erste Verbindung

1. PC und Smartphone mit demselben Netzwerk verbinden.
2. In der Windows-App **Handy koppeln** wählen.
3. Auf dem Smartphone in Marea den gewünschten Ordner auswählen und den QR-Code scannen.
4. Die Kopplung nur bestätigen, wenn beide Geräte dieselbe Zahl anzeigen.

## Updates

Ab Version 1.12.0 findest du unter Windows **Updates** in der Kopfzeile und unter Android in **Einstellungen → Updates**. Die automatische Suche lässt sich auf jedem Gerät getrennt einschalten. Marea prüft dann beim Öffnen höchstens einmal täglich, ob eine neuere Version verfügbar ist. GitHub erhält beim Abruf die IP-Adresse. Die lokale Dateiübertragung funktioniert auch ohne Internet.

Die Dateien `updates.json` und `updates.sig` dienen der Updateprüfung in den Apps. Für die manuelle Installation genügt das passende Paket.

Dieses Repository enthält nur Informationen zur Auslieferung. Die von GitHub automatisch erzeugten Quellarchive enthalten keine App-Projektdateien.
