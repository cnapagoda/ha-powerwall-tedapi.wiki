# Tesla tariff (cloud)

The tariff is what Tesla's **Time-Based Control** optimises against: when it charges from the grid, when it discharges and when it exports. Tesla keeps it in its cloud — the Powerwall gateway has no local copy and TEDAPI can't read or change it — so this feature only works with a **cloud backup** (Owner API or Tesla Fleet / Teslemetry).

## Turning it on

**Settings → Devices & services → Tesla Powerwall TEDAPI → Configure → Settings → Tesla tariff (cloud)**. The option only appears once a cloud backup is set up. It is off by default.

When on, you get:

| | What it does |
|---|---|
| **Sensor "Tesla tariff"** | State: the tariff name. Attributes: `utility`, `season`, `period` (e.g. `ON_PEAK`), `buy_rate`, `sell_rate` for the current time, `backend`, and `tariff` — the raw tariff (kept out of the recorder database). Refreshed every 6 hours. |
| **Action `tesla_tedapi.get_tariff`** | Reads the tariff now and returns it as raw JSON (`response_variable`). |
| **Action `tesla_tedapi.set_tariff`** | Sends new time-of-use settings to Tesla. `dry_run` is **on by default**. |

## The two formats

Tesla **reads** and **writes** the tariff in different shapes. This is the part that catches people out: you can't send back what `get_tariff` returns.

| | Read (`get_tariff`) | Write (`set_tariff`) |
|---|---|---|
| Wrapper | the tariff itself | `{"tariff_content_v2": { … }}` |
| Rates | `energy_charges.<season>.<period>: 0.44` | `energy_charges.<season>.rates.<period>: 0.44` |
| Periods | `seasons.<season>.tou_periods.<period>: [ranges]` | `seasons.<season>.tou_periods.<period>.periods: [ranges]` |
| Feed-in | `sell_tariff.energy_charges` (same as rates above) | `sell_tariff.energy_charges` (with `rates`) |

A time range is `{"fromDayOfWeek": 0, "toDayOfWeek": 6, "fromHour": 16, "fromMinute": 0, "toHour": 23, "toMinute": 0}`. Days run from Monday = 0 to Sunday = 6. A range can cross midnight (`fromHour` 23, `toHour` 11), and the same start and end time means the whole day.

### Read format (what `get_tariff` returns)

```json
{
  "name": "ZeroHero", "utility": "GloBird", "code": "GB-ZH",
  "seasons": {"Year": {"fromMonth": 1, "toMonth": 12, "fromDay": 1, "toDay": 31,
    "tou_periods": {
      "OFF_PEAK":     [{"fromDayOfWeek": 0, "toDayOfWeek": 6, "fromHour": 11, "fromMinute": 0, "toHour": 14, "toMinute": 0}],
      "ON_PEAK":      [{"fromDayOfWeek": 0, "toDayOfWeek": 6, "fromHour": 16, "fromMinute": 0, "toHour": 23, "toMinute": 0}],
      "PARTIAL_PEAK": [{"fromDayOfWeek": 0, "toDayOfWeek": 6, "fromHour": 23, "fromMinute": 0, "toHour": 11, "toMinute": 0},
                       {"fromDayOfWeek": 0, "toDayOfWeek": 6, "fromHour": 14, "fromMinute": 0, "toHour": 16, "toMinute": 0}]}}},
  "energy_charges": {"ALL": {"ALL": 0}, "Year": {"OFF_PEAK": 0.0, "ON_PEAK": 0.583, "PARTIAL_PEAK": 0.44}},
  "sell_tariff": {"energy_charges": {"ALL": {"ALL": 0}, "Year": {"OFF_PEAK": 0.0, "ON_PEAK": 0.02, "PARTIAL_PEAK": 0.0}}}
}
```

### Write format (what `set_tariff` takes)

```json
{
  "tariff_content_v2": {
    "name": "ZeroHero", "utility": "GloBird",
    "seasons": {"Year": {"fromMonth": 1, "toMonth": 12, "fromDay": 1, "toDay": 31,
      "tou_periods": {
        "OFF_PEAK":     {"periods": [{"fromDayOfWeek": 0, "toDayOfWeek": 6, "fromHour": 11, "fromMinute": 0, "toHour": 14, "toMinute": 0}]},
        "ON_PEAK":      {"periods": [{"fromDayOfWeek": 0, "toDayOfWeek": 6, "fromHour": 16, "fromMinute": 0, "toHour": 23, "toMinute": 0}]},
        "PARTIAL_PEAK": {"periods": [{"fromDayOfWeek": 0, "toDayOfWeek": 6, "fromHour": 23, "fromMinute": 0, "toHour": 11, "toMinute": 0},
                                     {"fromDayOfWeek": 0, "toDayOfWeek": 6, "fromHour": 14, "fromMinute": 0, "toHour": 16, "toMinute": 0}]}}}},
    "energy_charges": {"ALL": {"rates": {"ALL": 0}}, "Year": {"rates": {"OFF_PEAK": 0.0, "ON_PEAK": 0.583, "PARTIAL_PEAK": 0.44}}},
    "sell_tariff": {"energy_charges": {"ALL": {"rates": {"ALL": 0}}, "Year": {"rates": {"OFF_PEAK": 0.0, "ON_PEAK": 0.02, "PARTIAL_PEAK": 0.0}}}}
  }
}
```

## Worked example: change one rate

1. **Back up the current tariff** — keep the response somewhere safe:
   ```yaml
   action: tesla_tedapi.get_tariff
   response_variable: current
   ```
2. **Convert** it to the write format: wrap it in `tariff_content_v2`, put each season's rates under `rates`, and each period's ranges under `periods` (see the table above).
3. **Change the rate** you want, e.g. `ON_PEAK` 0.583 → 0.60.
4. **Dry run** (the default) — checks the shape, lists what Tesla would change (`warnings`) and shows what would be sent, without sending:
   ```yaml
   action: tesla_tedapi.set_tariff
   data:
     tou_settings: { "tariff_content_v2": { ... } }
   ```
5. **Send** it with `dry_run: false`. The integration then reads the tariff back, for up to 25 seconds by default. `status` is:
   - `confirmed`: Tesla shows the rates you sent.
   - `pending` (Owner API only): Tesla doesn't show them yet; checked again in 35 minutes, with a repair if they still differ.
   - `mismatch`: Tesla shows other rates; a repair says so. It clears once Tesla shows the rates you sent.
   - `unchanged` (with `only_if_changed`): these are the rates last sent, or Tesla already shows them; nothing was sent.

## Dynamic prices (2.5.0)

The **Dynamic price tariff** blueprint keeps Tesla's tariff in step with a price forecast, so the Powerwall can stay in **Time-Based Control** instead of being dispatched. Every 30 minutes it builds 48 half-hour periods for the next 24 hours from the forecast and sends them with `set_tariff`.

- Defaults are for **Amber**. For **Octopus Energy** set the attribute to `rates` and the keys to `start`, `end`, `value_inc_vat`. For **Nord Pool** (the custom integration) set the attributes to `raw_today, raw_tomorrow` and the keys to `start`, `end`, `value`. Use the price scale for prices in cents.
- Start with the **dry run** (on by default): it shows the price range and what Tesla would change, and sends nothing.
- Put the Powerwall in **Time-Based Control** yourself.
- Don't combine it with **Amber SmartShift** (it needs Self-Powered) or **PowerSync** (it writes the tariff itself).
- With wholesale prices, expect Tesla to store negative prices as 0 and raise a buy price that's below the sell price.
- Each write is a cloud command. On a Tesla Fleet developer account or a Teslemetry plan it counts towards your use. Unchanged rates aren't sent again, so it's at most 48 writes a day.

For your own automations, `set_tariff` also takes `read_back` (`full`, `once` or `none`) and `only_if_changed`.

## What to expect from Tesla

- If you send the read format, `set_tariff` refuses it and says so; nothing is sent.
- Tesla may store a tariff in its own form (names, extra periods). The read-back compares **rates** (buy and sell per season and period), not names or layout.
- Tesla changes some rates itself: negative rates become 0, and a buy rate below the sell rate is raised to match. The dry run warns about both, and the read-back allows for them.
- Tesla leaves out fields that are 0 (a free rate, a range ending on Monday), so a tariff read back may look shorter than the one sent.
- The dry run also warns about hours of a day in no period (or in two), days of the year in no season, prices without periods, and a missing `sell_tariff`.
- Only `tariff_content_v2` is sent; other keys are refused.
- A tariff from the Tesla app's utility list may be replaced by your custom one; Tesla shows custom tariffs as "Custom" in the app.
- Cloud writes can be slow and are rate-limited by Tesla. If Tesla doesn't answer in time, the write may still have been applied — check with `get_tariff` before sending again.

## Warnings

- **Cloud only.** Nothing here runs locally.
- **It changes how Time-Based Control behaves** — charging, discharging and exports, and so your bill. Keep a backup from `get_tariff` before writing.
- If your own automations set the Powerwall's mode, reserve and export directly (as most do with this integration), Tesla's tariff only matters while the Powerwall is in Time-Based Control.