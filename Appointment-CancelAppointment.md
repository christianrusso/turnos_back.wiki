**Appointment CancelAppointment**
----

  Un cliente cancela un turno

* **URL**

  api/Appointment/CancelAppointment

*  **URL Params**

   **Required:**
 
   `Authorization= Bearer [token]`


* **Method:**

  `POST`


* **Data Params**

   **Required:**
 
   `Id=[integer]` (id del apointment) <br />
   `Comment=[string]` (motivo) <br />

* **Sample Call:**

```json
{
	"Id": 18,
	"Comment": "no puedo ir",

}
```
