# Troubleshooting (FAQ)

---

### ❌ API Key errors
- **Symptom:** Log shows `ForbiddenError`.  
- **Cause:** API Key invalid or lacking permissions.  
- **Solution:** Verify that your API Key is valid in [Meteocat API portal](https://apidocs.meteocat.gencat.cat/).

#### ✅ How to check your API Key permissions

You can test your API Key using **Postman** or any software that allows making **HTTP GET requests**.

1. **Download Postman** (https://www.postman.com/downloads/) or a similar tool.  
2. **Create a new GET request**.  
3. **Use the following URLs** to test different resources of the Meteocat API:

- **Towns:** [https://api.meteo.cat/referencia/v1/municipis?](https://api.meteo.cat/referencia/v1/municipis?)

![alt](https://private-user-images.githubusercontent.com/77553975/463795759-548c2453-522f-43a3-b99a-c9d89fdf6444.jpeg?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTc1NDQxMDQsIm5iZiI6MTc1NzU0MzgwNCwicGF0aCI6Ii83NzU1Mzk3NS80NjM3OTU3NTktNTQ4YzI0NTMtNTIyZi00M2EzLWI5OWEtYzlkODlmZGY2NDQ0LmpwZWc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUwOTEwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MDkxMFQyMjM2NDRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hMDI3MjQyMGE2MWY3NzNiYzM4MDIzMGExMjBhMjM0NzgxZjU3ZTMzMzZlOWY3OTlhMDhmN2ZlNzcxNTdiMGRmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.bAsb5_0bm33ekURJB_W6CBU3pvvH8kOo9AZyoypDYuQ)


- **Variables:**  [https://api.meteo.cat/xema/v1/variables/mesurades/metadades](https://api.meteo.cat/xema/v1/variables/mesurades/metadades)

![alt](https://private-user-images.githubusercontent.com/77553975/487426791-913004df-ab95-4fc0-a3b5-aac1f293ed9f.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTc1NDQzMjksIm5iZiI6MTc1NzU0NDAyOSwicGF0aCI6Ii83NzU1Mzk3NS80ODc0MjY3OTEtOTEzMDA0ZGYtYWI5NS00ZmMwLWEzYjUtYWFjMWYyOTNlZDlmLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA5MTAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwOTEwVDIyNDAyOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWE1YWU0MDJlNTRiNGE2Nzg1YjBkMTc1MWQ5N2UwMWFjMzM2ODZhOTM4YzI2NDdhM2Q3NTExMmM2YmRlM2MxNGQmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.TZl9FrZopX2PKfi7X5oHXNMfTJICP05GkEksWPKm_7E)


- **Symbols:**  [https://api.meteo.cat/referencia/v1/simbols](https://api.meteo.cat/referencia/v1/simbols)

![alt](https://private-user-images.githubusercontent.com/77553975/487432925-b5faf273-c8cd-48d2-a2fd-89ca64804feb.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NTc1NDQzMjksIm5iZiI6MTc1NzU0NDAyOSwicGF0aCI6Ii83NzU1Mzk3NS80ODc0MzI5MjUtYjVmYWYyNzMtYzhjZC00OGQyLWEyZmQtODljYTY0ODA0ZmViLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNTA5MTAlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjUwOTEwVDIyNDAyOVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPWU5YTI4YjIzMjY5NTBkMzg0OTllZDYwNTgzOTMxMzQwYzg0NmZmYTI1NzMzYWNlZTEyMDY4ZjZiNjU4NzA1OTEmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0In0.EyEgCTIQ17KPgP0pjC001xDgQqhKjWAZ3R5OTVQYigI)

- **Quotes:** [https://api.meteo.cat/quotes/v1/consum-actual](https://api.meteo.cat/quotes/v1/consum-actual)

    And you should see something like this:

    ```
    {
        "client": {
            "nom": "XXX XXXXXXXX"
        },
        "plans": [
            {
                "nom": "Referència Bàsic",
                "periode": "Mensual",
                "maxConsultes": 2000,
                "consultesRestants": 2000,
                "consultesRealitzades": 0
            },
            {
                "nom": "XDDE_250",
                "periode": "Mensual",
                "maxConsultes": 250,
                "consultesRestants": 249,
                "consultesRealitzades": 1
            },
            {
                "nom": "Quota",
                "periode": "Mensual",
                "maxConsultes": 300,
                "consultesRestants": 299,
                "consultesRealitzades": 1
            },
            {
                "nom": "Predicció_100",
                "periode": "Mensual",
                "maxConsultes": 100,
                "consultesRestants": 98,
                "consultesRealitzades": 2
            },
            {
                "nom": "XEMA_750 OD",
                "periode": "Mensual",
                "maxConsultes": 750,
                "consultesRestants": 747,
                "consultesRealitzades": 3
            }
        ]
    }
    ```

4. **Add the required headers** for authentication. For Meteocat API:
     - Content-Type: **application/json**
     - x-api-key: **YOUR_API_KEY**


5. **Send the GET request**.  
   - If the request returns **HTTP 200**, the API Key has permission for that resource.  
   - If it returns **HTTP 403 (Forbidden)**, your API Key lacks the required permission.  
   - If it returns **HTTP 401 (Unauthorized)**, the API Key is invalid.  

> ℹ️ You can repeat these tests for each resource (towns, stations, variables, symbols, quotes) to check which permissions are enabled.


---

### ❌ Missing assets
- **Symptom:** Integration fails or towns/stations list is empty.  
- **Cause:** Some `assets/*.json` files are missing.  
- **Solution:** Use the **Regenerate assets** option from the configuration menu.

![alt](https://raw.githubusercontent.com/figorr/meteocat/master/images/options.png)  

---

### ❌ Connection problems
- **Symptom:** Integration does not load data.  
- **Cause:** Meteocat API unavailable.  
- **Solution:** Wait and retry later. The integration will continue working with cached data.  

---

⬅️ [Options](Options) | ➡️ [Contributing](Contributing)

