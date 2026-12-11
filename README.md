<img src="https://github.com/geertmeersman/eeveemobility/raw/main/custom_components/eeveemobility/brand/logo.png"
     alt="Eevee Mobility"
     align="right"
     style="width: 200px; margin-right: 10px;" />

# Eevee Mobility for Home Assistant

A Home Assistant integration to monitor your [Eevee Mobility](https://eeveemobility.com/) electric vehicle(s). It connects to the Eevee Mobility API and exposes your car data, fleet info, trips, charging sessions and GPS location as entities in Home Assistant.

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

---

[![Maintainer](https://img.shields.io/badge/maintainer-Geert%20Meersman-green?style=for-the-badge&logo=github)](https://github.com/geertmeersman)
[![Buy me an Omer](https://img.shields.io/badge/Buy%20me%20an%20Omer-donate-yellow?style=for-the-badge&logo=buymeacoffee)](https://www.buymeacoffee.com/geertmeersman)

[![MIT License](https://img.shields.io/github/license/geertmeersman/eeveemobility?style=flat-square)](https://github.com/geertmeersman/eeveemobility/blob/master/LICENSE)
[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5.svg?style=flat-square)](https://github.com/hacs/integration)

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg?style=flat-square)](https://my.home-assistant.io/redirect/hacs_repository/?owner=geertmeersman&repository=eeveemobility&category=integration)

[![GitHub Issues](https://img.shields.io/github/issues/geertmeersman/eeveemobility)](https://github.com/geertmeersman/eeveemobility/issues)
[![Resolve Time](http://isitmaintained.com/badge/resolution/geertmeersman/eeveemobility.svg)](http://isitmaintained.com/project/geertmeersman/eeveemobility)
[![Open Issues](http://isitmaintained.com/badge/open/geertmeersman/eeveemobility.svg)](http://isitmaintained.com/project/geertmeersman/eeveemobility)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen.svg)](https://github.com/geertmeersman/eeveemobility/pulls)

[![Validation Status](https://github.com/geertmeersman/eeveemobility/actions/workflows/validate.yml/badge.svg)](https://github.com/geertmeersman/eeveemobility/actions/workflows/validate.yml)
[![Python](https://img.shields.io/badge/Python-FFD43B?logo=python)](https://github.com/geertmeersman/eeveemobility/search?l=python)
[![Latest Release](https://img.shields.io/github/v/release/geertmeersman/eeveemobility?logo=github)](https://github.com/geertmeersman/eeveemobility/releases)
[![Downloads (latest release)](https://img.shields.io/github/downloads/geertmeersman/eeveemobility/latest/total)](https://github.com/geertmeersman/eeveemobility/releases/latest)
[![Last Commit](https://img.shields.io/github/last-commit/geertmeersman/eeveemobility)](https://github.com/geertmeersman/eeveemobility/commits)

---

## Table of contents

- [Eevee Mobility for Home Assistant](#eevee-mobility-for-home-assistant)
  - [Features](#features)
  - [Table of contents](#table-of-contents)
  - [Installation](#installation)
    - [Using the Home Assistant Marketplace (recommended)](#using-the-home-assistant-marketplace-recommended)
    - [Manual](#manual)
  - [Contributions](#contributions)
  - [Troubleshooting](#troubleshooting)

## Installation

### Using the [Home Assistant Marketplace](https://www.home-assistant.io/integrations/marketplace/) (recommended)

**Click on this button:**

[![Open your Home Assistant instance and open the repository inside the Home Assistant Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg?style=flat-square)](https://my.home-assistant.io/redirect/hacs_repository/?owner=geertmeersman&repository=eeveemobility&category=integration)

**or follow these steps:**

1. Simply search for `Eevee Mobility` in the Home Assistant Marketplace and install it easily.
2. Restart Home Assistant
3. Go to **Settings > Devices & Services > Integrations** and add `Eevee Mobility`.
4. Enter your Eevee Mobility email and password.

### Manual Installation

1. Copy the `custom_components/eeveemobility` directory to `config/custom_components/eeveemobility` in your Home Assistant setup.
2. Restart Home Assistant.
3. Follow steps 3 and 4 from the Marketplace installation.

---

## Contributions

Contributions are welcome! Please read the [Contribution Guidelines](CONTRIBUTING.md) before submitting a PR.

---

## Troubleshooting

→ Full troubleshooting guide: [docs/troubleshooting.md](docs/troubleshooting.md)

---

## License

[MIT](LICENSE) © [Geert Meersman](https://github.com/geertmeersman)
