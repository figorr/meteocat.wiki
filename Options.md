# Options

The Meteocat integration allows you to reconfigure settings without reinstalling it.

Go to:  
`Settings > Devices & Services > Meteocat > Configure`

---

## Available Options

- **Update API Key and limits**  
  Change the API key, its issue date, the expiry reminder setting, and all API plan limits at the same time.  
  - Leave **API Key** empty to keep the current key.  
  - Changing the issue date recalculates the estimated expiry date and reschedules the reminder.  
  - The reminder is disabled by default. When enabled, it creates a persistent notification 3 days before expiry and updates it when the configured date is reached. It does not force reauthentication; reauthentication is only requested when Meteocat rejects the key.  
  - When entering a different key, set its issue date so the reminder matches the new key.  

- **Update limits only**  
  Modify API plan limits, keeping the same API Key.  

- **Regenerate assets**  
  Re-download `assets` files (`towns.json`, `stations.json`, `variables.json`, `symbols.json`, or `stations_<town_id>.json`).  

  > ℹ️ If the Meteocat API is unavailable, the integration will still start, and you can retry later.

- **Update coordinates and elevation**  
  Change the default station coordinates and elevation that were set during the first setup. So you can use your location coordinates and elevation for more accurate sun and moon data.

- **Force data update**  
  Force the data update for just one or even for multiple options at a time. Please be aware of your quota limits, each data update will consume an API call. If you force the data update for example for hourly and daily data at the same time ... this means 2 API calls, not just one.

  Selecting **Alerts** also refreshes the public SMP feed and recalculates the regional alert sensors. The public feed does not consume API quota, so this adds no extra API calls.
  
> ℹ️ The **API Key Date** and **API Key Reminder** diagnostic sensors reflect the current options. Use the **API Key Fingerprint** sensor to identify entries that share the same API key.

## Accessing the Options Menu

You can access the Options Menu in two ways, both inside the integration:

- **Setup Options**  

  ![Setup Options menu](images/setup_options.png)

- **System Options**  

  ![System Options menu](images/system_options.png)

  Once inside, you will see the following options:  

  ![Available Options](images/options.png)

- **Force data update process**  

  ![System Options menu](images/system_options.png)

  Once inside, pick up the force update data option:  

  ![Available Options](images/force_data_update.png)

  A reminder about the quota consumption.

  ![Quota reminder](images/data_update_info.png)

  Confirm you are aware of your quota limits and send the confirmation to continue with the force update process.

  ![Quota reminder confirmation](images/data_update_check_and_send.png)

  Pick up the data you want to force the update. You can pick up one or multiple data to force the update at the same time.

  ![Force data update selection](images/data_update_selection.png)

  Confirm the data you want to refresh.

  ![Force data update confirmation](images/data_update_confirmation.png)

  Wait until the update process finished and the success message pops up. Then click the finish button.

  ![Force data update success](images/data_update_success.png)

📌 If you encounter issues, see [Troubleshooting](Troubleshooting).

---

⬅️ [Extra Attributes](Extra-Attributes) | ➡️ [Uninstallation](Uninstallation)
