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

