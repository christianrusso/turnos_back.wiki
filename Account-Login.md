**Account Login**
----
Login de clinicas y clientes

* **URL**

/Api/Account/Login

* **Method:**
  
  <_The request type_>

  `POST` 
  
*  **URL Params**

  Nada

* **Data Params**


   **Required:**
 
   `Email=[string]`<br />
   `Password=[string]`


* **Success Response:**
  


  * **Code:** 200 OK<br />
    **Content:** `{ token : eyJhbGciOiJIUzI1NiIsI...., logo: data:image/png;base64,iVB..... }`
 
* **Error Response:**

  * **Code:** 500 Internal Server Error <br />
    **Content:** `Nombre de usuario o contraseña invalidos.`
