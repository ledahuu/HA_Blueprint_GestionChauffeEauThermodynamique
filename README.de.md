# Steuerung eines thermodynamischen Warmwasserbereiters (Home Assistant Blueprint)

[Français](README.md) | [English](README.en.md) | **Deutsch**

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fledahuu%2FHA_Blueprint_GestionChauffeEauThermodynamique%2Fblob%2Fmain%2Fgestion_chauffe-eau-thermodynamique_en.yaml)

Home Assistant Blueprint zur Optimierung eines thermodynamischen Warmwasserbereiters (z. B. Thermor Aéromax / Atlantic Cozytouch über Overkiz).

## Funktionen
- **Wetter- & Temperaturspitzen-Optimierung**: heizt tagsüber mit der Wärmepumpe, wenn die prognostizierte Höchsttemperatur über dem Schwellenwert liegt, sonst in der Nebenzeit (Niedertarif).
- **Saisonale Nebenzeiten** (`activer_hc_saisonnieres`): getrennte Zeitpläne für Winter (`01.11. – 31.03.`) und Sommer (`01.04. – 31.10.`, Nacht + Nachmittag).
- **Ganztägige Nebenzeittage** (`jours_hc_complets`): z. B. Mittwoch und Wochenende — priorisiert die Wärmepumpe zur Tages-Höchsttemperatur.
- **Temperatur- & Duschsicherheit**:
  - `nombre_douches_securite` (`1–6`): passt Morgenkomfortschwelle und Solltemperatur automatisch an (`42 + 4 × Duschen`, begrenzt auf `50–62 °C`), inklusive Nachheizung vor Ende der Nebenzeit.
  - `forcer_temperature` + `temperature_forcee` (`50–62 °C`): sofortige manuelle Sollwert-Übersteuerung.
  - `seuil_secours_eau`: startet Notheizung bei Anwesenheit (verschoben, wenn eine reguläre Heizphase unmittelbar bevorsteht).
- **Wärmepumpenschutz**: minimale Nachttemperatur (`seuil_temp_nuit`), Ausweichmodus (`electric`, `performance`, `high_demand`) oder Verschiebung auf das Tagesmaximum.
- **Abwesenheitssteuerung**: aktiviert/deaktiviert den Abwesenheitsmodus über eine Präsenz- oder Abwesenheitsentität.
- **Mehrsprachig**: Logbuch-Einträge und Benachrichtigungen in **FR / EN / DE** (Wahl über `langue` / `Notification & Logbook Language`).

## Installation
Über die Schaltfläche **Import Blueprint** oben importieren oder die YAML-Datei in `config/blueprints/automation/MesBluePrints/` kopieren und anschließend die Automatisierungen in Home Assistant neu laden (**Einstellungen → Automatisierungen & Szenen → Blueprints**).
