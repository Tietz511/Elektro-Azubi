# Elektro Azubi 3D (Android, Kotlin + Jetpack Compose)

Interaktive, animierte 3D-Lernmodule für die Ausbildung Elektroniker/in für Energie- und Gebäudetechnik.

1. In Android Studio öffnen (File > Open), Gradle-Sync abwarten.
2. Grünen Play-Button drücken (Emulator oder Handy).

Neue Lektionen: in `Lessons.kt` ein weiteres `Lektion(...)` zur Liste hinzufügen.
Die 3D-Engine (`Engine3D.kt`) bietet box, line, polyline, dot, arrow, label.

## APK ohne Android Studio bauen (GitHub)
1. Kostenloses Konto auf github.com, neues Repository anlegen.
2. Alle Dateien dieses Ordners hochladen (inkl. Ordner .github).
3. Reiter "Actions" > "APK bauen" läuft automatisch (ca. 5–10 Min.).
4. Nach dem grünen Haken unten bei "Artifacts" die APK herunterladen und aufs Handy kopieren.
