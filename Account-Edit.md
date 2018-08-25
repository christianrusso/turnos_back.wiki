**Account Edit**
----
  Editar una cuenta del tipo Clinica

* **URL**

  Api/account/register

*  **URL Params**

   **Required:**
 
   `Authorization= Bearer [token]`


* **Method:**

  `POST`


* **Data Params**

   **Required:**
 
   `Email=[string]` <br />
   `OldPassword=[string > 8 caracteres]` <br />
   `NewPassword=[string > 8 caracteres]` <br />

* **Sample Call:**

```json
{
  "email":"sabrina3@orbit.com.ar",
  "OldPassword":"Sabrina!1a",
  "NewPassword": "1682951!Abmtoba"
}
```
