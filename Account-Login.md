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
    **Content:** `{ token : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJjbGluaWNhMUBhc2QuY29tIiwianRpIjoiODlhOTNkYWUtMjg4YS00OGZlLWI0Y2UtYTQyMTk0N2I0ZjUwIiwiaHR0cDovL3NjaGVtYXMueG1sc29hcC5vcmcvd3MvMjAwNS8wNS9pZGVudGl0eS9jbGFpbXMvbmFtZWlkZW50aWZpZXIiOiIxIiwiaHR0cDovL3NjaGVtYXMubWljcm9zb2Z0LmNvbS93cy8yMDA4LzA2L2lkZW50aXR5L2NsYWltcy9yb2xlIjoiQWRtaW5pc3RyYXRvciIsImV4cCI6MTUzNTMwOTE0NiwiaXNzIjoiaHR0cDovL3lvdXJkb21haW4uY29tIiwiYXVkIjoiaHR0cDovL3lvdXJkb21haW4uY29tIn0.h193391ckhDpEa-t9U_7fGJ1vydpn7jxOtJdGpoDrwY, 
logo: data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFoAAAAoBAMAAACMbPD7AAAAG1BMVEXMzMyWlpbFxcWjo6OqqqqxsbGcnJy+vr63t7eN+fR5AAAACXBIWXMAAA7EAAAOxAGVKw4bAAAApElEQVQ4je2QsQrCQBBEJ5fLpt2AHxCJWCc2WkZFsTwx9kcQ0ypK6lR+t3eInWw6q3vVLrwdlgECgcAvVFXqy3dm7GvR1ubczMxnjjnZ7ESbclqmJZK6B54c3x6iHYGsslBdByyYMBft2BwZDLxcvuHIXUuoatu6bEwHFGDK5ewUhf8bJ4t7lhUjf9Nw8J2oduWW0U7Sq9ETX2Tvbaxr0Q4E/s8bo1sUV4qjWrAAAAAASUVORK5CYII= }`
 
* **Error Response:**

  * **Code:** 500 Internal Server Error <br />
    **Content:** `Nombre de usuario o contraseña invalidos.`
