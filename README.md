# Gestion Chauffe-eau Thermodynamique / Thermodynamic Water Heater / Warmwasserbereiter

[Français](#français) | [English](#english) | [Deutsch](#deutsch)

---

## Français

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fledahuu%2FHA_Blueprint_GestionChauffeEauThermodynamique%2Fblob%2Fmain%2Fgestion_chauffe-eau-thermodynamique.yaml)

Blueprint Home Assistant pour optimiser le pilotage d'un chauffe-eau thermodynamique (ex. Thermor Aéromax / Atlantic Cozytouch via Overkiz).

### Fonctionnalités
- **Optimisation météo & pic de chaleur** : chauffe en journée à la PAC lorsque la température extérieure dépasse le seuil configuré, sinon en Heures Creuses.
- **Optimisation automatique coût / COP** (`activer_optimisation_cout`, `prix_kwh_hp`, `prix_kwh_hc`, `type_prise_air`) : compare automatiquement le coût thermique jour (`prix_jour / COP(T_max)`) et nuit (`prix_hc / COP(T_min_nuit)`) selon le type de prise d'air (extérieur ou local technique) pour choisir le créneau le plus économique.
- **Historique journalier du coût & kWh** (`sonde_energie`, `entite_historique_cout`, `entite_ref_energie`) : calcule heure par heure la consommation (`Wh` ou `kWh`) au tarif actif (**HP** ou **HC**) et stocke les 12 derniers jours (`JJ/MM:X.XX€(X.Xk)|...`) pour affichage dans une carte Lovelace Markdown.
- **Surplus photovoltaïque & Hystérésis** (`capteur_surplus_pv`, `seuil_surplus_pv`, `hysteresis_chauffe`) : exploite le surplus solaire gratuit en journée et évite les relances inutiles si l'eau est déjà proche de la consigne.
- **Cycle anti-légionellose hebdomadaire** (`activer_anti_legionellose`, `jour_anti_legionellose`, `temperature_anti_legionellose`) : montée sanitaire optionnelle à `60–65 °C` une fois par semaine.
- **Interface structurée en sections** : paramètres regroupés en 6 sections repliables et déclencheurs filtrés pour éviter les exécutions parasites.
- **Heures Creuses saisonnières** (`activer_hc_saisonnieres`) : plages Hiver (`01/11 – 31/03`) et Été (`01/04 – 31/10`, nuit + après-midi).
- **Jours complets en Heures Creuses** (`jours_hc_complets`) : ex. mercredi et week-end, priorise la PAC au pic de chaleur en journée.
- **Sécurité température & douches** :
  - `nombre_douches_securite` (`1–6`) : ajuste automatiquement la consigne (`42 + 4 × douches`, bornée `50–62 °C`) et assure un rattrapage avant la fin des Heures Creuses.
  - `forcer_temperature` + `temperature_forcee` (`50–62 °C`) : forçage manuel immédiat.
  - `seuil_secours_eau` : déclenche une chauffe d'urgence hors absence (avec report si une chauffe normale est imminente).
- **Protection PAC** : seuil nocturne minimal (`seuil_temp_nuit`), mode hors plage (`electric`, `performance`, `high_demand`) ou report au pic de chaleur.
- **Gestion d'absence** : active/désactive le mode absent selon une entité de présence ou d'absence.
- **Multi-langue** : messages de journal (`logbook`) et notifications en **FR / EN / DE**.

### Installation
> [!IMPORTANT]
> **Prérequis sur le chauffe-eau / Cozytouch :** Désactivez impérativement sur le **panneau de contrôle du chauffe-eau** (et dans l'application Cozytouch) toute **programmation horaire, mode Auto/Éco+ ou plage Heures Creuses interne**, et passez le ballon en **mode Manuel / chauffe autorisée 24h/24**. Sinon, la programmation interne du ballon reste prioritaire et bloque les démarrages pilotés par Home Assistant (notamment la nuit).

Cliquez sur **Import Blueprint** ci-dessus ou copiez `gestion_chauffe-eau-thermodynamique.yaml` dans `config/blueprints/automation/MesBluePrints/` puis rechargez les automatisations dans Home Assistant (**Paramètres → Automatisations et scènes → Blueprints**).

#### Helpers optionnels (pour l'historique journalier du coût)
Dans **Paramètres → Appareils et services → Entrées → Créer une entrée**, créez :
1. **Texte (`input_text`)** — ex. `Historique Coût Chauffe-eau` :
   - Longueur min : `0`, Longueur max : **`255`**, Mode : `text`
2. **Nombre (`input_number`)** — ex. `Référence Énergie Chauffe-eau` :
   - Min : `0`, Max : `1000000`, Pas : **`0.001`**, Unité : **`kWh`**, Mode : `Champ de saisie (box)`

Sélectionnez ces 2 entrées (ainsi que votre capteur d'énergie `sensor.*`) dans la section **Tarifs, Optimisation Coût/COP & Surplus Solaire** du blueprint.

#### Carte Lovelace Markdown (Historique du coût)
```yaml
type: markdown
title: Historique journalier du coût (12 j)
content: |
  {% set raw = states('input_text.historique_cout_chauffe_eau') %}
  {% if raw in ['unknown', 'unavailable', ''] %}
  En attente du premier relevé horaire (prochaine heure pile).
  {% else %}
  {% set entries = raw.split('|') | reject('eq', '') | list %}
  {% set ns = namespace(total=0.0, total_kwh=0.0) %}
  | Date | Coût | Énergie |
  | :--- | :---: | :---: |
  {% for e in entries %}{% set p = e.split(':') %}{% set body = p[1] %}{% set eur = body.split('€')[0] | float(0) %}{% set kwh = body.split('(')[1].replace('k)', '') | float(0) if '(' in body else 0.0 %}{% set ns.total = ns.total + eur %}{% set ns.total_kwh = ns.total_kwh + kwh %}| {{ p[0] }} | **{{ '%.2f' | format(eur) }} €** | {{ '%.1f' | format(kwh) }} kWh |
  {% endfor %}
  **Total ({{ entries | length }} j) : {{ '%.2f' | format(ns.total) }} € ({{ '%.1f' | format(ns.total_kwh) }} kWh)**
  {% endif %}
```

---

## English

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fledahuu%2FHA_Blueprint_GestionChauffeEauThermodynamique%2Fblob%2Fmain%2Fgestion_chauffe-eau-thermodynamique_en.yaml)

Home Assistant blueprint to optimize a thermodynamic (heat pump) water heater (e.g., Thermor Aéromax / Atlantic Cozytouch via Overkiz).

### Features
- **Weather & peak-temperature optimization**: heats during the daytime with the heat pump when the forecast maximum exceeds the threshold, otherwise during off-peak hours.
- **Automatic cost / COP optimization** (`activer_optimisation_cout`, `prix_kwh_hp`, `prix_kwh_hc`, `type_prise_air`): automatically compares daytime thermal cost (`day_price / COP(T_max)`) vs night cost (`off_peak_price / COP(T_min_night)`) adapted to air intake location (outdoor or indoor utility room) to select the cheapest slot.
- **Daily cost & kWh history** (`sonde_energie`, `entite_historique_cout`, `entite_ref_energie`): computes hourly energy consumption (`Wh` or `kWh`) at the active rate (**Peak** or **Off-Peak**) and stores the last 12 days (`DD/MM:X.XX€(X.Xk)|...`) for display in a Lovelace Markdown card.
- **Solar PV surplus & Hysteresis** (`capteur_surplus_pv`, `seuil_surplus_pv`, `hysteresis_chauffe`): uses free daytime PV surplus and skips unnecessary reheating when water is already near setpoint.
- **Weekly anti-legionella cycle** (`activer_anti_legionellose`, `jour_anti_legionellose`, `temperature_anti_legionellose`): optional weekly sanitary boost (`60–65 °C`).
- **Collapsible UI sections**: inputs organized into 6 clean sections with filtered triggers to eliminate idle automation evaluations.
- **Seasonal off-peak hours** (`activer_hc_saisonnieres`): separate Winter (`Nov 1 – Mar 31`) and Summer (`Apr 1 – Oct 31`, night + afternoon) schedules.
- **Full off-peak days** (`jours_hc_complets`): e.g., Wednesday and weekend — prioritizes heat pump heating at the daytime temperature peak.
- **Temperature & shower safety**:
  - `nombre_douches_securite` (`1–6`): automatically adjusts the morning comfort threshold and tank setpoint (`42 + 4 × showers`, clamped `50–62 °C`) with a catch-up check before the end of off-peak hours.
  - `forcer_temperature` + `temperature_forcee` (`50–62 °C`): immediate manual setpoint override.
  - `seuil_secours_eau`: triggers emergency heating when away is off (deferred if a normal heating slot is imminent).
- **Heat pump protection**: minimum night temperature threshold (`seuil_temp_nuit`), out-of-range fallback mode (`electric`, `performance`, `high_demand`), or defer to daytime peak.
- **Away management**: toggles away mode from a presence or absence entity.
- **Multilingual**: logbook entries and notifications in **FR / EN / DE**.

### Installation
> [!IMPORTANT]
> **Water heater / Cozytouch prerequisite:** On the **water heater control panel** (and in the Cozytouch app), make sure to **disable all built-in schedules, Auto/Eco+ modes, and internal off-peak timers**, and set the unit to **Manual mode / 24-7 heating allowed**. Otherwise, the water heater's internal schedule takes priority and blocks Home Assistant from starting heating cycles (especially at night).

Use the **Import Blueprint** button above, or copy `gestion_chauffe-eau-thermodynamique_en.yaml` into `config/blueprints/automation/MesBluePrints/` and reload automations in Home Assistant (**Settings → Automations & scenes → Blueprints**).

#### Optional Helpers (for Daily Cost History)
Under **Settings → Devices & services → Helpers → Create Helper**, create:
1. **Text (`input_text`)** — e.g. `Water Heater Cost History`:
   - Min length: `0`, Max length: **`255`**, Mode: `text`
2. **Number (`input_number`)** — e.g. `Water Heater Energy Reference`:
   - Min: `0`, Max: `1000000`, Step: **`0.001`**, Unit: **`kWh`**, Mode: `Input box`

Select both helpers (and your `sensor.*` energy meter) under the **Tariffs, Cost/COP Optimization & PV Surplus** section of the blueprint.

#### Lovelace Markdown Card (Cost History)
```yaml
type: markdown
title: Daily Cost History (12 d)
content: |
  {% set raw = states('input_text.historique_cout_chauffe_eau') %}
  {% if raw in ['unknown', 'unavailable', ''] %}
  Waiting for the first hourly reading (next top of the hour).
  {% else %}
  {% set entries = raw.split('|') | reject('eq', '') | list %}
  {% set ns = namespace(total=0.0, total_kwh=0.0) %}
  | Date | Cost | Energy |
  | :--- | :---: | :---: |
  {% for e in entries %}{% set p = e.split(':') %}{% set body = p[1] %}{% set eur = body.split('€')[0] | float(0) %}{% set kwh = body.split('(')[1].replace('k)', '') | float(0) if '(' in body else 0.0 %}{% set ns.total = ns.total + eur %}{% set ns.total_kwh = ns.total_kwh + kwh %}| {{ p[0] }} | **{{ '%.2f' | format(eur) }} €** | {{ '%.1f' | format(kwh) }} kWh |
  {% endfor %}
  **Total ({{ entries | length }} d): {{ '%.2f' | format(ns.total) }} € ({{ '%.1f' | format(ns.total_kwh) }} kWh)**
  {% endif %}
```

---

## Deutsch

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fledahuu%2FHA_Blueprint_GestionChauffeEauThermodynamique%2Fblob%2Fmain%2Fgestion_chauffe-eau-thermodynamique_en.yaml)

Home Assistant Blueprint zur Optimierung eines thermodynamischen Warmwasserbereiters (z. B. Thermor Aéromax / Atlantic Cozytouch über Overkiz).

### Funktionen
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

### Installation
> [!IMPORTANT]
> **Voraussetzung am Warmwasserbereiter / Cozytouch:** Deaktivieren Sie am **Bedienfeld des Warmwasserbereiters** (und in der Cozytouch-App) unbedingt **alle internen Zeitprogramme, Auto-/Eco+-Modi und internen Niedertarif-Zeitfenster**, und stellen Sie das Gerät auf **Manuell / Heizen rund um die Uhr (24/7)**. Andernfalls hat das interne Geräteprogramm Vorrang und blockiert die von Home Assistant gesteuerten Heizphasen (insbesondere nachts).

Über die Schaltfläche **Import Blueprint** oben importieren oder die YAML-Datei in `config/blueprints/automation/MesBluePrints/` kopieren und anschließend die Automatisierungen in Home Assistant neu laden (**Einstellungen → Automatisierungen & Szenen → Blueprints**).
