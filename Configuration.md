# Configuration

After installation, go to `Settings > Devices & Services`, select `+ Add Integration`, and choose **Meteocat**:

---

## Step 1. API key and expiry details

![Login](images/login.png)

On the first screen, enter:

- **API Key** *(required)*: the key issued by Meteocat.  
- **API key issue date** *(recommended)*: the date the key was issued. It defaults to today, cannot be in the future, and is used to estimate expiry 12 months later.  
- **Notify me before the API key expires** *(optional)*: enables expiry reminders. It requires an issue date.  

> The issue date and reminder setting are stored per config entry. If several entries share the same API key, use the **API Key Fingerprint** diagnostic sensor to identify them.

### How expiry reminders work

- A persistent notification is created **3 days before** the estimated expiry at **09:00 local time**.  
- When the configured expiry date is reached, the notification is updated to explain that Meteocat may still accept the key temporarily.  
- The integration does **not** request reauthentication just because the date has passed. Reauthentication starts only when Meteocat rejects the key with a forbidden error.  
- If reminders are disabled, no notification is created; rejection handling still works.  

See [Usage](Usage) for the API key diagnostic sensors.

---

## Step 2. Pick a Town

The town picker is searchable: type part of the municipality name or its code to filter the list. The `+` button only lets you enter a search value; values that do not match a real municipality are rejected.

The screenshots show the initial field, the filtered list while typing, and the selected municipality code.

![Town Picker](images/pick_town.png)

![Town Picker filtered](images/pick_town_search.png)

![Town Picker selected](images/pick_town_confirm.png)

---

## Step 3. Pick a Station

![Station Picker](images/pick_station.png)

---

## Step 4. Set API Limits

![API Limits](images/api_limits.png)

---

## Step 5. Select an Area

![Area](images/pick_area.png)

---

## Final Result

If successful, the device will appear in Home Assistant:  
![Device](images/devices.png)

The diagnostic sensors include **API Key Date**, **API Key Reminder**, and **API Key Fingerprint**. See [Usage](Usage) for details.

---

📌 Continue to [Usage](Usage).

---


⬅️ [Installation](Installation) | ➡️ [Usage](Usage)
