**Account Remove**
----
  Elimina una cuenta del tipo Clinica

* **URL**

  Api/account/register

*  **URL Params**
 
   **Required:**
 
   `Authorization = Bearer [token]`


* **Method:**

  `POST`
  
*  **URL Params**

   nada


* **Data Params**

   **Required:**
 
   `Email=[string]` <br />
   `Password=[string > 8 caracteres]` <br />

* **Sample Call:**

```json
{
  "email":"sabrina3@orbit.com.ar",
  "password":"Sabrina!1a"
}
```
