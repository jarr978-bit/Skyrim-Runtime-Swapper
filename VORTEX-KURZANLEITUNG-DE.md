# Skyrim Runtime Swapper: Vortex-Kurzanleitung

**Eine Collection bringt den Swapper schon mit? Installiere kein zweites Paket.** Lass Vortex die von der Collection vorgesehenen Pakete und Abhängigkeiten installieren. Führe in Vortex die Bereitstellung aus (*Deploy Mods*) und starte Skyrim über den vorhandenen **SKSE-Eintrag der Collection**. Wähle nicht auf eigene Faust eine andere Skyrim-Version oder ein anderes Swapper-Paket.

## Eigenes Mod-Setup ohne Collection

1. **Zielversion und Profil wählen.** Dein Mod-Setup bestimmt, ob du Skyrim **1.6.640**, **1.6.1170** oder **1.5.97** brauchst. SKSE und seine Plugins müssen zu dieser Zielversion passen. Für einen neuen Downgrade setzt das Projekt unveränderte, passende Steam-Dateien von **1.7.104** voraus. Die Unterschiede zwischen BoBW, BoAW und BoAW-Clean stehen in der [Profilübersicht](docs/modules/ROOT/pages/profiles.adoc).
2. **Genau ein passendes Paket installieren.** Lade das Archiv bei [Nexus Mods](https://www.nexusmods.com/skyrimspecialedition/mods/189855) herunter, installiere und aktiviere es in Vortex. Der Mod-Typ **Engine Injector** wird vom Paket automatisch gesetzt. Lass ihn so und führe *Deploy Mods* aus.
3. **Bereitstellung prüfen, dann SKSE starten.** `version.dll`, `SkyrimRuntimeSwapper.exe` und der Ordner `RuntimeSwap` mit `patches` gehören in den Spielordner neben `SkyrimSE.exe`, nicht nach `Data`. Starte über den passenden SKSE-Eintrag in Vortex (`skse64_loader.exe`).

## Wenn Skyrim nicht startet

- **SKSE meldet eine falsche Version und SRS erscheint gar nicht:** Prüfe, ob Vortex das Paket bereitgestellt hat, nur ein Swapper-Paket aktiv ist und du den richtigen SKSE-Eintrag gestartet hast.
- **Die Collection meldet vor der Installation eine falsche Spielversion:** Diese Prüfung kommt vor dem Versionswechsel durch SRS. Vergleiche die Steam-Version mit der Anforderung der Collection. Tausche keine Spieldateien von Hand aus, nur um die Warnung loszuwerden.
- **SRS zeigt einen Fehler:** Lies zuerst diesen Dialog und sichere die Diagnose über **Copy logs**, falls verfügbar. Das SRS-Protokoll liegt üblicherweise unter `Documents/My Games/Skyrim Special Edition/SKSE/SkyrimRuntimeSwapper.log`. Lösche keine Wiederherstellungsdaten.

**Wichtig:** Im automatischen Modus stellt SRS nach dem Beenden die Ausgangsversion wieder her. Im dauerhaften Modus bleibt die Zielversion aktiv, bis du sie über das SRS-Bedienfenster wiederherstellst. Siehe [Speichermodi](docs/modules/ROOT/pages/storage_modes.adoc) und [Fehlerbehebung](docs/modules/ROOT/pages/troubleshooting.adoc).

[Englische Projektübersicht](README.md) · [Vortex-Dokumentation des Projekts](docs/modules/ROOT/pages/mod_managers.adoc)
