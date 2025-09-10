# Troubleshooting (FAQ)

---

### ❌ API Key errors
- **Symptom:** Log shows `ForbiddenError`.  
- **Cause:** API Key invalid or lacking permissions.  
- **Solution:** Verify that your API Key is valid in [Meteocat API portal](https://apidocs.meteocat.gencat.cat/).  

---

### ❌ Missing assets
- **Symptom:** Integration fails or towns/stations list is empty.  
- **Cause:** Some `assets/*.json` files are missing.  
- **Solution:** Use the **Regenerate assets** option from the configuration menu.  

---

### ❌ Connection problems
- **Symptom:** Integration does not load data.  
- **Cause:** Meteocat API unavailable.  
- **Solution:** Wait and retry later. The integration will continue working with cached data.  

---

⬅️ [Options](Options) | ➡️ [Contributing](Contributing)

