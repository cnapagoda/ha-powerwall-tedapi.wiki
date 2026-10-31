# Blueprints: price sensors by retailer

The blueprints take any sensor whose state is a price per kWh. Pick the one your retailer's integration provides; check the unit (dollars, pounds, euros or cents) and set the thresholds in the same unit.

| Region | Integration | Import price sensor | Feed-in price sensor | Notes |
|---|---|---|---|---|
| Australia | Amber Electric (core) | `sensor.<site>_general_price` | `sensor.<site>_feed_in_price` | 5-minute prices in $/kWh. Feed-in is the price you're paid; it goes negative in sunny middays. A spike is often above $1/kWh. |
| Australia | Localvolts (HACS) | its import price sensor | its export price sensor | Check the sign convention of its export price. |
| UK | Octopus Energy (HACS, BottlecapDave) | `sensor.octopus_energy_electricity_<meter>_current_rate` | `sensor.octopus_energy_electricity_<meter>_export_current_rate` | Agile prices change every 30 minutes and can go negative ("plunge pricing"). Rates are in £/kWh. |
| Europe | Nord Pool (core) | `sensor.nord_pool_<area>_current_price` | same price, if your feed-in follows the spot price | Prices exclude your network fees and taxes; set thresholds with that in mind. |
| Europe | Tibber (core) | `sensor.electricity_price_<home>` | — | Tibber's price includes fees. |
| Europe | ENTSO-E, EnergyZero, easyEnergy, Frank Energie | their current price sensor | their feed-in price sensor, if any | Hourly or 15-minute spot prices. |
| US | ComEd Hourly Pricing (core) | `sensor.comed_5_minute_price` or `..._current_hour_average_price` | — | Prices are in cents/kWh. |
| US (fixed time-of-use) | — | — | — | Use the **Time-of-use** blueprint with your utility's peak and off-peak hours. |

## Suggested starting points

- **Stop exporting at negative feed-in prices:** threshold `0`, 5 minutes.
- **Charge when import is cheap:** threshold `0` (charge only when you are paid to import), or your cheapest typical price.
- **Export on a price spike:** a threshold well above your usual peak feed-in price, and a floor that leaves enough for the evening.

## Things to check

- If Tesla's own optimisation (operation mode **autonomous**), a VPP or another integration also controls the Powerwall, keep **Leave Tesla's own optimisation alone** on, or the two will fight.
- Battery dispatch may affect your Powerwall warranty. See the README's Safety section.
