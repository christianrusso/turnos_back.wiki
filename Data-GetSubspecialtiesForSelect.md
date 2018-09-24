**Data GetSubspecialtiesForSelect**
----
Devuelve TODAS las subespcialidades disponbiles dada una especialidad.

* **URL**

/Api/Data/GetSubspecialtiesForSelect

* **Method:**

  `POST` 
  
*  **URL Params**

  Nada

* **Data Params**


   **Required:**
 
   `Id=[int]`<br />


* **Success Response:**
  


  * **Code:** 200 OK<br />
    **Content:** `{ token : eyJhbGciOiJIUzI1NiIsI...., logo: data:image/png;base64,iVB..... }`
 
* **Error Response:**

  * **Code:** 500 Internal Server Error <br />
    **Content:** `Nombre de usuario o contraseña invalidos.`
