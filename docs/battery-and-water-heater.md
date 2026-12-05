# Night charging of a home battery around the water heater (Marstek Venus + smart meter)

**Goal.** Charge a home battery during off-peak hours without ever tripping the main breaker, and only after the electric water heater has finished its own off-peak heating.

## Home Assistant side
- The battery is polled every 60 s by a small status bridge exposed over HTTP and read by a `rest` sensor with the state of charge as the state and cell voltages, temperatures, grid power, etc. as attributes.
- Energy counters come from `integration` (Riemann, trapezoidal) sensors on the battery's power-in / power-out.
- A template sensor adds up instantaneous solar power across two systems (a Zendure unit and the battery's own PV input).
- The water heater is on a smart plug with an energy counter (shown in the Energy dashboard); its state is also readable by the voice assistant. We did not build an HA automation that controls it.

## Night charge script (cron every 15 min, 01:00-07:00 only)
Outside the window it does nothing, except putting the battery back in Auto if it had left it charging.
1. Read the French Linky meter through a Zigbee TIC dongle: power = **current x voltage** (the dongle's power sensor lags), and the "off-peak hours active" flag.
2. Estimate house load without the battery (meter power plus battery charging power).
3. Once the load has been above 2300 W (the water heater heating) and has dropped back, start charging at 2000 W.
4. Charging uses the battery's **local UDP JSON-RPC API** (`ES.SetMode`, mode `Passive`, negative power = charge, with a short countdown `cd_time` of 30 min). The command is renewed at every run, so **if the script dies, charging stops by itself within 30 min**.
5. Stop at 100 % state of charge or at 06:45 and return to `Auto`. Never charge at midday (solar).
Safety: two failures in a row -> back to Auto and an alert file; charge cut if the meter exceeds 5500 W (subscribed limit 6000 W); a morning check puts the battery back in Auto if it stayed in Passive.

## What went wrong (so you can avoid it)
One night the battery did not charge. The script read Home Assistant at an **old hard-coded address** after Home Assistant had moved to another machine; the old machine was off, and a port-forwarding relay had hidden the problem during the migration. Fixed by changing the URL; charging resumed at 04:30 at 2000 W from 10 % state of charge. Same mistake found in a second script the same morning.

## Limits
- It only knows the water heater through meter power, not by controlling it.
- No tariff or weather forecast logic yet; rule is purely time + meter based.

## Help wanted
- Solar-surplus water heater diverter logic that cooperates with the battery.
- Smarter scheduling (tariff, forecast, state of charge target), and alert design for "battery silent".
