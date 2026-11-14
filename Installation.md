# Installation

Starting with Home Assistant 2026.11, [HACS is built into Home Assistant as the Marketplace](https://www.home-assistant.io/integrations/marketplace/). On Home Assistant 2026.10 or older, use the HACS instructions below.

---

## 🔹 Marketplace (Home Assistant 2026.11 or newer)

### From the catalog

1. Go to `Settings > Marketplace`.  
2. Search for **Meteocat** and open its repository page.  
3. Select **Install** and follow the configuration instructions.  
4. Restart Home Assistant only if it asks you to do so.  

### Using a custom repository

Use this only if **Meteocat** is not available in the Marketplace catalog.

1. Go to `Settings > Marketplace`.  
2. Select **Add from link** and enter `https://github.com/figorr/meteocat`.  
3. Select **Add**. A GitHub connection is required for custom repositories.  
4. Open the **Meteocat** repository, select **Install**, and follow the configuration instructions.  

---

## 🔹 HACS (Home Assistant 2026.10 or older)

### From the store

1. Open **HACS**.  
2. Search for **Meteocat** and install it.  
3. Restart Home Assistant.  
4. Go to `Settings > Devices & Services`.  
5. Click `+ Add Integration` and search for **Meteocat**.  

### Using a custom repository

1. Add a [custom repository](https://hacs.xyz/docs/faq/custom_repositories/).  
2. Download the integration from HACS.  
3. Restart Home Assistant.  
4. Go to `Settings > Devices & Services`.  
5. Click `+ Add Integration` and search for **Meteocat**.  

---

## 🔹 Manual Installation

1. Copy the folder `custom_components/meteocat` into your Home Assistant `config` folder.  
2. Restart Home Assistant.  
3. Add the integration manually.  

---

📌 Next step: [Configuration](Configuration).

---

⬅️ [Breaking Changes](Breaking-Changes) | ➡️ [Configuration](Configuration)
