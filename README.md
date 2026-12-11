<img src="https://github.com/geertmeersman/eeveemobility/raw/main/custom_components/eeveemobility/brand/logo.png"
     alt="Eevee Mobililty"
     align="right"
     style="width: 200px;margin-right: 10px;" />

# Eevee Mobility for Home Assistant

A Home Assistant integration to monitor your [Eevee Mobility](https://eeveemobility.com/) electric vehicle(s). It connects to the Eevee Mobility API and exposes your car data, fleet info, trips, charging sessions and GPS location as entities in Home Assistant.

---

<!-- [START BADGES] -->
<!-- Please keep comment here to allow auto update -->

[![maintainer](https://img.shields.io/badge/maintainer-Geert%20Meersman-green?style=for-the-badge&logo=github)](https://github.com/geertmeersman)
[![buyme_coffee](https://img.shields.io/badge/Buy%20me%20an%20Omer-donate-yellow?style=for-the-badge&logo=buymeacoffee)](https://www.buymeacoffee.com/geertmeersman)

[![MIT License](https://img.shields.io/github/license/geertmeersman/eeveemobility?style=flat-square)](https://github.com/geertmeersman/eeveemobility/blob/master/LICENSE)
[![hacs_badge](https://img.shields.io/badge/HACS-Default-41BDF5.svg?style=flat-square)](https://github.com/hacs/integration)

[![Open your Home Assistant instance and open the repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg?style=flat-square)](https://my.home-assistant.io/redirect/hacs_repository/?owner=geertmeersman&repository=eeveemobility&category=integration)

[![GitHub issues](https://img.shields.io/github/issues/geertmeersman/eeveemobility)](https://github.com/geertmeersman/eeveemobility/issues)
[![Average time to resolve an issue](http://isitmaintained.com/badge/resolution/geertmeersman/eeveemobility.svg)](http://isitmaintained.com/project/geertmeersman/eeveemobility)
[![Percentage of issues still open](http://isitmaintained.com/badge/open/geertmeersman/eeveemobility.svg)](http://isitmaintained.com/project/geertmeersman/eeveemobility)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg)](https://github.com/geertmeersman/eeveemobility/pulls)

[![Hacs and Hassfest validation](https://github.com/geertmeersman/eeveemobility/actions/workflows/validate.yml/badge.svg)](https://github.com/geertmeersman/eeveemobility/actions/workflows/validate.yml)
[![Python](https://img.shields.io/badge/Python-FFD43B?logo=python)](https://github.com/geertmeersman/eeveemobility/search?l=python)

[![manifest version](https://img.shields.io/github/manifest-json/v/geertmeersman/eeveemobility/master?filename=custom_components%2Feeveemobility%2Fmanifest.json)](https://github.com/geertmeersman/eeveemobility)
[![github release](https://img.shields.io/github/v/release/geertmeersman/eeveemobility?logo=github)](https://github.com/geertmeersman/eeveemobility/releases)
[![github release date](https://img.shields.io/github/release-date/geertmeersman/eeveemobility)](https://github.com/geertmeersman/eeveemobility/releases)
[![Downloads (latest release)](https://img.shields.io/github/downloads/geertmeersman/eeveemobility/latest/total)](https://github.com/geertmeersman/eeveemobility/releases/latest)
[![github last-commit](https://img.shields.io/github/last-commit/geertmeersman/eeveemobility)](https://github.com/geertmeersman/eeveemobility/commits)
[![github contributors](https://img.shields.io/github/contributors/geertmeersman/eeveemobility)](https://github.com/geertmeersman/eeveemobility/graphs/contributors)
[![github commit activity](https://img.shields.io/github/commit-activity/y/geertmeersman/eeveemobility?logo=github)](https://github.com/geertmeersman/eeveemobility/commits/main)

<!-- [END BADGES] -->

## Features

### Sensors (per car)

| Sensor | Description | Unit |
| --- | --- | --- |
| Car | Display name + full car details as attributes | — |
| Battery | Current battery level | % |
| Range | Current estimated range | km |
| Odometer | Total distance driven | km |
| License | License plate number | — |
| Is Charging | Whether the car is currently charging | boolean |
| Carbon Emission Saved | Total CO₂ saved compared to a combustion car | kg |
| State | Current state: `parked`, `driving`, `charging` or `plugged_in` | — |
| Events | Total number of events with full event history as attributes | — |
| Addresses | Number of known addresses with address list as attributes | — |
| Last Trip | Distance of the last completed trip | km |
| Last Charging Session | Cost of the last completed charging session | currency |

### Sensors (per fleet)

| Sensor | Description |
| --- | --- |
| Fleet | Fleet name + membership details as attributes |
| Payout Rate | Reimbursement rate per km for fleet usage |

### Sensors (account)

| Sensor | Description |
| --- | --- |
| User | Account email + full profile details as attributes |

### Device Tracker

| Entity | Description |
| --- | --- |
| GPS Tracker | Real-time GPS position of the car based on the latest event (parked, driving or charging) |

## Table of contents

- [Eevee Mobility for Home Assistant](#eevee-mobility-for-home-assistant)
  - [Features](#features)
  - [Table of contents](#table-of-contents)
  - [Installation](#installation)
    - [Using the Home Assistant Marketplace (recommended)](#using-the-home-assistant-marketplace-recommended)
    - [Manual](#manual)
  - [Contributions are welcome!](#contributions-are-welcome)
  - [Troubleshooting](#troubleshooting)
    - [Frequently asked questions](#frequently-asked-questions)
    - [Enable debug logging](#enable-debug-logging)
    - [Disable debug logging and download logs](#disable-debug-logging-and-download-logs)
  - [Lovelace examples](#lovelace-examples)
  - [Screenshots](#screenshots)

## Installation

### Using the [Home Assistant Marketplace](https://www.home-assistant.io/integrations/marketplace/) (recommended)

**Click on this button:**

[![Open your Home Assistant instance and open the repository inside the Home Assistant Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg?style=flat-square)](https://my.home-assistant.io/redirect/hacs_repository/?owner=geertmeersman&repository=eeveemobility&category=integration)

**or follow these steps:**

1. Simply search for `Eevee Mobility` in the Home Assistant Marketplace and install it easily.
2. Restart Home Assistant
3. Add the 'Eevee Mobility' integration via HA Settings > 'Devices and Services' > 'Integrations'
4. Provide your Eevee Mobility email and password

### Manual

1. Copy the `custom_components/eeveemobility` directory of this repository as `config/custom_components/eeveemobility` in your Home Assistant installation.
2. Restart Home Assistant
3. Add the 'Eevee Mobility' integration via HA Settings > 'Devices and Services' > 'Integrations'
4. Provide your Eevee Mobility email and password

This integration will set up the following platforms.

| Platform        | Description                                 |
| --------------- | ------------------------------------------- |
| `sensor`        | Car, fleet and account sensors              |
| `device_tracker`| GPS location tracker per car                |

## Contributions are welcome!

If you want to contribute to this please read the [Contribution guidelines](CONTRIBUTING.md)

## Troubleshooting

### Frequently asked questions

### Enable debug logging

To enable debug logging, go to Settings -> Devices & Services and then click the triple dots for the Eevee Mobility integration and click Enable Debug Logging.

![enable-debug-logging](https://raw.githubusercontent.com/geertmeersman/eeveemobility/main/images/screenshots/enable-debug-logging.gif)

### Disable debug logging and download logs

Once you enable debug logging, you ideally need to make the error happen. Run your automation, change up your device or whatever was giving you an error and then come back and disable Debug Logging. Disabling debug logging is the same as enabling, but now you will see Disable Debug Logging. After you disable debug logging, it will automatically prompt you to download your log file. Please provide this logfile.

![disable-debug-logging](https://raw.githubusercontent.com/geertmeersman/eeveemobility/main/images/screenshots/disable-debug-logging.gif)

## Lovelace examples

## Screenshots
