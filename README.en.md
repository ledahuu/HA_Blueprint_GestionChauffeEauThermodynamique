# Thermodynamic Water Heater Management (Home Assistant Blueprint)

[Français](README.md) | **English** | [Deutsch](README.de.md)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fledahuu%2FHA_Blueprint_GestionChauffeEauThermodynamique%2Fblob%2Fmain%2Fgestion_chauffe-eau-thermodynamique_en.yaml)

Home Assistant blueprint to optimize a thermodynamic (heat pump) water heater (e.g., Thermor Aéromax / Atlantic Cozytouch via Overkiz).

## Features
- **Weather & peak-temperature optimization**: heats during the daytime with the heat pump when the forecast maximum exceeds the threshold, otherwise during off-peak hours.
- **Seasonal off-peak hours** (`activer_hc_saisonnieres`): separate Winter (`Nov 1 – Mar 31`) and Summer (`Apr 1 – Oct 31`, night + afternoon) schedules.
- **Full off-peak days** (`jours_hc_complets`): e.g., Wednesday and weekend — prioritizes heat pump heating at the daytime temperature peak.
- **Temperature & shower safety**:
  - `nombre_douches_securite` (`1–6`): automatically adjusts the morning comfort threshold and tank setpoint (`42 + 4 × showers`, clamped `50–62 °C`) with a catch-up check before the end of off-peak hours.
  - `forcer_temperature` + `temperature_forcee` (`50–62 °C`): immediate manual setpoint override.
  - `seuil_secours_eau`: triggers emergency heating when away is off (deferred if a normal heating slot is imminent).
- **Heat pump protection**: minimum night temperature threshold (`seuil_temp_nuit`), out-of-range fallback mode (`electric`, `performance`, `high_demand`), or defer to daytime peak.
- **Away management**: toggles away mode from a presence or absence entity.
- **Multilingual**: logbook entries and notifications in **FR / EN / DE**.

## Installation
Use the **Import Blueprint** button above, or copy `gestion_chauffe-eau-thermodynamique_en.yaml` into `config/blueprints/automation/MesBluePrints/` and reload automations in Home Assistant (**Settings → Automations & scenes → Blueprints**).
