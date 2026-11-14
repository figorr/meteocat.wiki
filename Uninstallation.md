# 🗑️ Uninstalling the Meteocat Integration

There are two different situations where you may want to uninstall the Meteocat integration:

---

## 1. Upgrade with Breaking Changes

If a new version introduces **breaking changes** (e.g. v3.0.0):

1. Go to **Settings > Devices & Services > Integrations**.  
2. Find **Meteocat** and **remove all configured entries**.  
   ![Remove integration entry](images/remove_entry.png)  
3. **Restart Home Assistant**.  
4. Install the new version of the integration from the **Marketplace** on Home Assistant 2026.11 or newer, from **HACS** on Home Assistant 2026.10 or older, or manually.  
5. Configure the integration again with your API Key, town, and station.  

---

## 2. Completely remove the integration

If you no longer want to use Meteocat:

1. Go to **Settings > Devices & Services > Integrations**.  
2. Remove all Meteocat entries as described above.  
3. **Restart Home Assistant**.  
4. Remove the installed integration:  
   - **Home Assistant 2026.11 or newer:** go to **Settings > Marketplace**, open the **Meteocat** repository, select the three dots menu, and choose **Uninstall**.  
   - **Home Assistant 2026.10 or older:** go to **HACS > Integrations**, search for **Meteocat**, and click **Remove**.  
     ![Remove integration from HACS](images/remove_hacs.png)  
   - **Manual installation:** delete the `custom_components/meteocat` folder from your Home Assistant `config` folder.  

> ℹ️ The Marketplace cannot uninstall an integration while it is still configured. Remove the Meteocat entries first.

5. **Restart Home Assistant** again. After this, no trace of Meteocat will remain in your Home Assistant setup.

---

[◀️ Options](Options) | [Troubleshooting ▶️](Troubleshooting)
