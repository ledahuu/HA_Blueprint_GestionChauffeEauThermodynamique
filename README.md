# Gestion Chauffe-eau Thermodynamique (Home Assistant Blueprint)

**Français** | [English](README.en.md) | [Deutsch](README.de.md)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fledahuu%2FHA_Blueprint_GestionChauffeEauThermodynamique%2Fblob%2Fmain%2Fgestion_chauffe-eau-thermodynamique.yaml)

Blueprint Home Assistant pour optimiser le pilotage d'un chauffe-eau thermodynamique (ex. Thermor Aéromax / Atlantic Cozytouch via Overkiz).

## Fonctionnalités
- **Optimisation météo & pic de chaleur** : chauffe en journée à la PAC lorsque la température extérieure dépasse le seuil configuré, sinon en Heures Creuses.
- **Heures Creuses saisonnières** (`activer_hc_saisonnieres`) : plages Hiver (`01/11 – 31/03`) et Été (`01/04 – 31/10`, nuit + après-midi).
- **Jours complets en Heures Creuses** (`jours_hc_complets`) : ex. mercredi et week-end, priorise la PAC au pic de chaleur en journée.
- **Sécurité température & douches** :
  - `nombre_douches_securite` (`1–6`) : ajuste automatiquement la consigne (`42 + 4 × douches`, bornée `50–62 °C`) et assure un rattrapage avant la fin des Heures Creuses.
  - `forcer_temperature` + `temperature_forcee` (`50–62 °C`) : forçage manuel immédiat.
  - `seuil_secours_eau` : déclenche une chauffe d'urgence hors absence (avec report si une chauffe normale est imminente).
- **Protection PAC** : seuil nocturne minimal (`seuil_temp_nuit`), mode hors plage (`electric`, `performance`, `high_demand`) ou report au pic de chaleur.
- **Gestion d'absence** : active/désactive le mode absent selon une entité de présence ou d'absence.
- **Multi-langue** : messages de journal (`logbook`) et notifications en **FR / EN / DE**.

## Installation
Copiez `gestion_chauffe-eau-thermodynamique.yaml` dans `config/blueprints/automation/MesBluePrints/` puis rechargez les automatisations dans Home Assistant (**Paramètres → Automatisations et scènes → Blueprints**).
