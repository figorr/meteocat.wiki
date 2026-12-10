# Extra Attributes in Sensors

Some sensors in the Meteocat integration provide not only a state, but also **extra attributes** that contain additional information. These attributes can be very useful for understanding the full context of the data.

---

## Alerts Sensors

- **General Alert Sensor**  
  - **State:** number of open alerts.  
  - **Attributes:**
    - `alert_1`, `alert_2`, ...: active alert types.
    - `sources`: sources that contributed to the visible alerts (`api`, `public`, or both).
    - `api_alerts`: number of visible alerts supplied by the official API.
    - `public_alerts`: number of visible alerts supplied by the public SMP feed.
    - `api_updated`: last update time of the API alert cache, when available.
    - `public_updated`: last update time of the public SMP feed, when available.

  The sensor keeps one entry per meteor: duplicate episodes, or several alerts of the same type, count as one. `public_alerts` and `api_alerts` therefore count meteor types, not raw feed entries. Use `alerts_region` on the Public Alert Feed diagnostic sensor for a raw, per-comarca episode count.

- **Specific Alert Sensors** (e.g. *Rain Intensity Alert*)  
  - **State:**  
    - `"Open"` → the alert is active.  
    - `"Closed"` → no alert.  
  - **Attributes when open:**  
    - `Start`: e.g. *11 September 2025, 14:00:00*  
    - `End`: e.g. *13 September 2025, 01:59:00*  
    - `Region start` (`inicio_comarca`): first affected period for this comarca.
    - `Region end` (`fin_comarca`): last affected period for this comarca.
    - `Date`: e.g. *11 September 2025*  
    - `Period`: e.g. *14:00 - 20:00*  
    - `Source`: `api` or `public`, indicating which source supplied the selected alert.
    - `Threshold`: e.g. *Intensity > 20 mm / 30 minutes*  
    - `Level`: e.g. *1*  
    - `Hazard`: e.g. *1*  
    - `Comment`: additional information provided by Meteocat  

  The integration combines the official SMP API with the public SMP feed used by Meteocat's own alerts widget. The public feed is complementary, can update earlier, and does not consume API quota. Expired alerts are discarded even if a cached JSON file still contains them. `Start` and `End` describe the global alert episode; `Region start` and `Region end` describe the first and last periods affecting your configured comarca.

  📷 Example: Alert sensor with attributes in Home Assistant  

  ![Alert Attributes](images/alert_rain_intensity.png)

---

## Temperature Sensors

There are different types of temperature sensors, and it is important to understand the difference:

- **Max Temperature / Min Temperature**  
  Refer to the maximum or minimum value **between station updates**.

- **Max Temperature Today / Min Temperature Today**  
  Refer to the maximum or minimum value **for the whole day**.

  📷 Example: Max vs Max Today attributes  

  ![Temperature Attributes](images/temperature_sensors.png)


## Sun Sensors

- **Sun sensor**

  📷 Example: Sun sensor attributes 

  ![Sun Attributes](images/sun.png)

- **Sunrise sensor**

  📷 Example: Sunrise attributes 

  ![Sunrise Attributes](images/sunrise.png)

- **Sunset sensor**

  📷 Example: Sunset attributes 

  ![Sunset Attributes](images/sunset.png)


## Moon Sensors

- **Moon phase sensor**

  📷 Example: Moon sensor attributes 

  ![Moon Attributes](images/moon.png)

- **Moonrise sensor**

  📷 Example: Moonrise attributes 

  ![Moonrise Attributes](images/moonrise.png)

- **Moonset sensor**

  📷 Example: Moonset attributes 

  ![Moonset Attributes](images/moonset.png)

![Meteocat Card Astronomy tab](images/astronomy_tab.png)

### Astronomy attributes

The card's optional **Astronomy** tab uses these additional attributes:

- **Sun position sensor** (`sun`)
  - `today`: today's solar events (`dawn_*`, `sunrise`, `noon`, `sunset`, `dusk_*`, `midnight`) and `daylight_duration`.
  - `tomorrow`: the same block for tomorrow.
  - `blue_hour_morning_end`, `golden_hour_morning_end`, `golden_hour_evening_start`, `blue_hour_evening_start`: the light-band boundaries used by the daylight cycle bar.
  - `next_sunrise` / `next_sunset`: the next event after the current time, even when today's event has already passed.
  - `elevation` and `azimuth`: current solar position.
  - `latitude` / `longitude`: observer coordinates used by the sun hero globe.
  - `subsolar_latitude` / `subsolar_longitude`: geographic point where the sun is overhead, used to draw the day/night terminator.
  - `today_positions`: 15-minute samples of elevation, azimuth and subsolar point for the current local day, used by the interactive daylight slider.

- **Moon phase sensor** (`moon_phase`)
  - `next_full_moon`, `next_new_moon`, `next_first_quarter` and `next_last_quarter`: local dates of the next phases.
  - `illuminated_percentage`: current illuminated fraction.
  - `moonrise_current` / `moonset_current`: the rise/set pair for the current lunar cycle, which may cross midnight. The card uses this pair for the moon arc.

These attributes are additive; the existing flat solar event attributes and moon rise/set sensors remain available.

---

## Evapotranspiration (ETo) Sensors

- **ETo Daily** (`eto_daily`)  
  - **State:** accumulated reference evapotranspiration for the current UTC day (mm).  
  - **Attributes:** `method`, `date`, `eto_daily_mm`.  

- **ETo Hourly** (`eto_hourly`)  
  - **State:** reference evapotranspiration for the latest available hour (mm/h).  
  - **Attributes:** `method`, `date`, `eto_daily_mm`, `hourly` (full hourly series).  

  Both values are computed locally from the station data already downloaded by the integration, using the **FAO-56 Penman-Monteith** method (`gardenpy-meteocat`), so they consume **no additional API quota**.

### ⚠️ UTC timezone note

Station (XEMA) data timestamps and the derived ETo values are based on **UTC day boundaries** (`00:00 UTC`). This means:

- `eto_daily` resets to `0.00` at **00:00 UTC**, not at local midnight.  
  In Spain that is ~**02:00** in summer (UTC+2) and ~**01:00** in winter (UTC+1).
- The previous day's total is kept until the API publishes the first readings of the new UTC day.

Keep this timezone offset in mind if you build automations around daily ETo resets.

---

## UV Index

Meteocat's UVI forecast uses **local civil hours**, not UTC. The documentation places
the solar midday emphasis at **13:00 in winter** and **14:00 in summer**, and the
integration selects the value for the current local hour. No UTC conversion is applied
to the UVI `hour` field.

---

## Diagnostic Sensors

Some diagnostic sensors also provide extra attributes:

- **File-type diagnostic sensors**  
  - Attributes include the *date* or *date & time* when the data file was last updated.

  📷 Example: Diagnostic file sensor attributes  
  ![File Diagnostic Attributes](images/lightning_file.png)

- **Public Alert Feed diagnostic sensor**
  - **State:** `OK` when the public SMP feed is reachable, `Degraded` after technical failures, or `Unknown` before the first query.
  - **404 responses are not errors:** they mean there are no alerts for that day and keep the sensor in `OK`.
  - **Attributes:**
    - `last_result`: `ok`, `no_alerts`, `cached`, `error` or `unknown`.
    - `last_success`: last successful feed query.
    - `last_200`: last valid HTTP 200 response.
    - `last_error`: last technical error, if any.
    - `last_http_status`: last HTTP status received.
    - `http_statuses`: HTTP statuses for the last three-day query.
    - `consecutive_failures`: number of consecutive technical failures.
    - `alerts`: number of unique alert episodes in the latest feed, after removing duplicates repeated across the daily files and keeping the newest emission.
    - `region_id`: configured comarca identifier.
    - `region_name`: configured comarca name.
    - `alerts_region`: unique feed alerts that affect the configured comarca, including periods that start later.
    - `alerts_region_meteors`: number of distinct meteor types among those alerts.
    - `cache_age_seconds`: age of the cached public feed.

  The region alert sensor remains the source for active, de-duplicated alerts merged from the API and the public feed. `alerts_region` is a raw feed count: it can be higher because it includes future periods and does not merge the API. `alerts_region` counts episodes; `alerts_region_meteors` counts distinct meteor types among them.

- **Quota-type diagnostic sensors**  
  - Attributes include:  
    - `Period`  
    - `Max requests`  
    - `Requests made`  
    - `Requests remaining`

  📷 Example: Quota diagnostic sensor attributes  
  ![Quota Attributes](images/quote_xdde.png)

---

🔎 **Tip:** You can view attributes in Home Assistant by clicking on an entity and opening the **Attributes** dialog.

---

◀️ [Usage](Usage) | ▶️ [Options](Options)
