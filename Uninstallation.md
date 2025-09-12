# 🗑️ Uninstalling the Meteocat Integration

There are two different situations where you may want to uninstall the Meteocat integration:

---

## 1. Upgrade with Breaking Changes

If a new version introduces **breaking changes** (e.g. v3.0.0):

1. Go to **Settings > Devices & Services > Integrations**.  
2. Find **Meteocat** and **remove all configured entries**.  
   ![Remove integration entry](images/remove_entry.png)  
3. **Restart Home Assistant**.  
4. Install the new version of the integration (via HACS or manually).  
5. Configure the integration again with your API Key, town, and station.  

---

## 2. Completely remove the integration

If you no longer want to use Meteocat:

1. Go to **Settings > Devices & Services > Integrations**.  
2. Remove all Meteocat entries as described above.  
3. **Restart Home Assistant**.  
4. Go to **HACS > Integrations**.  
5. Search for **Meteocat** and click **Remove**.  
   ![Remove integration from HACS](images/remove_hacs.png)  

After this, **Restart Home Assistant** again and no trace of Meteocat will remain in your Home Assistant setup.

---

[◀️ Options](Options) | [Troubleshooting ▶️](Troubleshooting)
