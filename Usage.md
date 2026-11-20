# Usage

Once the integration is installed, Meteocat will create multiple entities in your Home Assistant system.

---

## Dynamic Sensors
These represent real-time weather data.  
![Dynamic Sensors](images/dynamic_sensors.png)

---

## Diagnostic Sensors
These represent API usage, limits, diagnostic information, and API key status.  
![Diagnostic Sensors](images/diagnostic_sensors.png)

The API key diagnostic sensors are:

- **API Key Date**: issue date, with `expiry_date` and `days_until_expiry` attributes.  
- **API Key Reminder**: whether expiry reminders are enabled.  
- **API Key Fingerprint**: short SHA-256 fingerprint used to identify entries that share the same API key. It cannot be used to recover the original key.  

The alert diagnostic sensor is:

- **Public Alert Feed**: health of the public SMP feed used to complement the official alerts API. Its state is `OK` when the feed is reachable, `Degraded` after technical failures, and `Unknown` before the first query. A `404` response is normal and means there are no alerts for that day. Attributes include `last_result`, `last_success`, `last_200`, `last_error`, `last_http_status`, `http_statuses`, `consecutive_failures`, `alerts` and `cache_age_seconds`.

---

## Changing Units

1. Open the **entity settings**.  
2. Click the cog icon (⚙️).  
3. Select `Unit of Measurement`.  
4. Choose the preferred unit from the dropdown.  

![Change Units](images/change_units.png)

📌 You can now fine-tune your Meteocat entities!  
Next: [Options](Options).
  
---

⬅️ [Configuration](Configuration) | ➡️ [Extra Attributes](Extra-Attributes)

