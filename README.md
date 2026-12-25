# Armenia Utility & District Reliability Stats (ArmAlert / ArmPulse)

Free public directory tracking official **water**, **electricity**, and **gas** outages, **European AQI air quality**, **nearby infrastructure (OSM)**, and **Yerevan Metro walking times** across **12 Yerevan districts** and **16 major cities in Armenia**.

## Live Services

- **Address & District Reliability Rankings (ArmPulse):** https://passport.armalert.app/en/top ([Հայերեն](https://passport.armalert.app/hy/top) · [Русский](https://passport.armalert.app/ru/top))
- **Check Any District or Street:** https://passport.armalert.app/en/check ([Հայերեն](https://passport.armalert.app/hy/check) · [Русский](https://passport.armalert.app/ru/check))
- **Water Outages (`jranjatum`):** https://armalert.app/
- **Electricity Outages (`luysi anjatum`):** https://luys.armalert.app/
- **Gas Outages (`gazanjatum`):** https://gaz.armalert.app/
- **Telegram Alerts Bot:** https://t.me/armwater_bot

## Yerevan 12-Month Snapshot (Dec 2025 – Dec 2026)

| District | Water notices | Emergency water | Gas notices | Infra & Metro Score |
|---|---:|---:|---:|---|
| [Kentron](https://passport.armalert.app/en/check/yerevan/kentron) | 641 | 627 | 12 | **9.6 (A)** |
| [Shengavit](https://passport.armalert.app/en/check/yerevan/shengavit) | 374 | 371 | 8 | **9.6 (A)** |
| [Arabkir](https://passport.armalert.app/en/check/yerevan/arabkir) | 715 | 707 | 11 | **7.7 (B)** |
| [Ajapnyak](https://passport.armalert.app/en/check/yerevan/ajapnyak) | 353 | 341 | 5 | **7.2 (B)** |
| [Nork-Marash](https://passport.armalert.app/en/check/yerevan/nork_marash) | 117 | 112 | 3 | **7.2 (B)** |
| [Malatia-Sebastia](https://passport.armalert.app/en/check/yerevan/malatia) | 506 | 497 | 9 | **7.1 (B)** |
| [Nor Nork](https://passport.armalert.app/en/check/yerevan/nor_nork) | 196 | 187 | 4 | **7.0 (B)** |
| [Avan](https://passport.armalert.app/en/check/yerevan/avan) | 95 | 92 | 4 | **6.9 (C)** |
| [Kanaker-Zeytun](https://passport.armalert.app/en/check/yerevan/kanaker_zeytun) | 226 | 219 | 5 | **6.7 (C)** |
| [Erebuni](https://passport.armalert.app/en/check/yerevan/erebuni) | 655 | 643 | 11 | **6.4 (C)** |
| [Davtashen](https://passport.armalert.app/en/check/yerevan/davtashen) | 126 | 121 | 2 | **5.6 (C)** |
| [Nubarashen](https://passport.armalert.app/en/check/yerevan/nubarashen) | 8 | 6 | 1 | **1.7 (F)** |

> Full interactive rankings & anti-rankings (water, gas, power, AQI, infrastructure, and metro walking times): https://passport.armalert.app/en/top

## Scoring Overview

- **Composite score (`1.0 – 10.0`, grades `A–F`):** Water (30%) · Electricity (25%) · Gas (15%) · Air Quality (15%) · Infrastructure & Metro (15%).
- **Context-aware severity:** emergency outages weigh more than planned maintenance; winter gas outages (Nov–Mar) carry higher impact; night water outages (00:00–06:00) carry lower impact.
- **Metro walkability (Yerevan only):** walking time `<= 15 min` adds a smooth bonus; `> 15 min` applies a smooth penalty. Regional cities without a metro system are never penalized.

## Data Sources

- Official public outage notices
- Open-Meteo (Air Quality & Climate)
- OpenStreetMap (nearby parks, schools, kindergartens, pharmacies, supermarkets, transit stops, and Yerevan Metro station coordinates)

*Independent informational project. Not affiliated with any utility provider.*
